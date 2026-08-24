# LAB090 - Admission control with Kyverno

An **admission controller** sits in the API request path: after authentication and authorization, but **before** the object is persisted to etcd. Two kinds matter here: **validating** (accept or reject the request) and **mutating** (change the object on the way in). Pod Security Admission (LAB074) is a built-in *validating* controller, but it only offers the three fixed PSS profiles. A **policy engine** lets you write your own rules and, unlike PSA, **mutate** resources.

**Kyverno** is the easiest policy engine to adopt. Its current policy types, `ValidatingPolicy` and `MutatingPolicy`, are supersets of the **Kubernetes built-in** `ValidatingAdmissionPolicy` / `MutatingAdmissionPolicy`, so the rules are written in **CEL**, the same expression language the platform itself uses. Kyverno then adds what the built-ins lack: mutation, background scans, PolicyReports, and exceptions. (Gatekeeper/OPA does a similar job but in its own language, **Rego**.)

> Standalone lab. Kyverno installs into namespace `kyverno`; test workloads go in `kyverno-demo`. Any cluster works (kind is fine). Uses Kyverno **1.19+** (the CEL policy types).

> The older `ClusterPolicy` (kyverno.io) YAML-pattern type still works but is **deprecated**; this lab uses the current `policies.kyverno.io/v1` types.

## Install Kyverno
```
kubectl create -f https://github.com/kyverno/kyverno/releases/latest/download/install.yaml
kubectl -n kyverno rollout status deploy/kyverno-admission-controller --timeout=180s
```
```
kubectl create ns kyverno-demo
```

## A. Validate in Audit mode
`require-limits.yaml` is a `ValidatingPolicy` that requires CPU and memory limits on every container (the rule from LAB072, now enforced centrally). Its `validationActions` starts as **Audit**: violations are recorded, not blocked, which is how you roll out a policy safely.
```
kubectl apply -f require-limits.yaml
```
Create a pod with no limits:
```
kubectl run bad -n kyverno-demo --image=busybox --restart=Never --command -- sleep 3600
```
**Expected:** the pod **is created** (Audit does not block). The violation is recorded in a **PolicyReport**, generated asynchronously, so wait ~30s:
```
kubectl get policyreports -n kyverno-demo
```
```
NAME     KIND   NAME   PASS   FAIL   WARN   ERROR   SKIP   AGE
<uid>    Pod    bad    0      1      0      0       0      33s
```
Auditing first lets you inventory violations before you start rejecting anything.

## B. Validate in Deny mode
Switch `validationActions` from `Audit` to **Deny** so violations are rejected at admission:
```
kubectl patch validatingpolicy require-limits --type json \
  -p='[{"op":"replace","path":"/spec/validationActions","value":["Deny"]}]'
```
Now a pod without limits is refused:
```
kubectl run bad2 -n kyverno-demo --image=busybox --restart=Never --command -- sleep 3600
```
**Expected:** blocked at the webhook:
```
Error from server: admission webhook "vpol.validate.kyverno.svc-fail" denied the request:
Policy require-limits failed: CPU and memory limits are required on every container.
```

## C. Mutate: inject a default
Validation **rejects** bad input; mutation **fixes** it. This is the thing PSA cannot do. `add-default-label.yaml` is a `MutatingPolicy` that adds a `team=default` label to any pod that does not already have one (the CEL expression returns an empty `Object{}` when a `team` label is present, so it never overwrites):
```
kubectl apply -f add-default-label.yaml
```
> **Order matters.** Mutation runs at **admission**, so it only affects pods created **after** the policy exists. It does not relabel pods that are already running (that is exactly why a pod created earlier would show no label).

Create a pod now, with limits (so it passes the Deny policy from step B) but no `team` label:
```
kubectl apply -n kyverno-demo -f - <<EOF
apiVersion: v1
kind: Pod
metadata:
  name: good
spec:
  containers:
  - name: app
    image: busybox
    command: ["sh","-c","sleep 3600"]
    resources:
      limits:
        cpu: 50m
        memory: 32Mi
EOF
```
Check that Kyverno added the label:
```
kubectl get pod good -n kyverno-demo -o jsonpath='{.metadata.labels}{"\n"}'
```
**Expected:** `{"team":"default"}`. The same mechanism can inject a default `securityContext`, add a sidecar, or set `imagePullPolicy`, turning "reject bad input" into "quietly correct it".

## PSA vs Kyverno vs Gatekeeper
- **Pod Security Admission** (LAB074): built in, zero install, but only the three fixed PSS profiles, and validate-only.
- **Kyverno**: `ValidatingPolicy` / `MutatingPolicy` built on the Kubernetes CEL admission types; can **validate** (Audit to observe, Deny to block) **and mutate**, plus PolicyReports and background scans. Easiest full policy engine to adopt.
- **Gatekeeper (OPA)**: also policy-as-code, but policies are written in **Rego** with a ConstraintTemplate + Constraint model. A powerful language at the cost of a steeper learning curve.

## Explore it yourself
* Roll a new policy out in `Audit`, inventory the PolicyReports across a namespace, then switch to `Deny`. Why is audit-first the safe pattern?
* Write a `ValidatingPolicy` CEL expression that blocks `privileged: true` containers (LAB074).
* Write a `MutatingPolicy` that injects `allowPrivilegeEscalation: false` into every container. Which is a better fit than PSA here?
* Enable `spec.evaluation.mutateExisting` on the mutate policy. How does that change which pods get the label?

## Cleanup
```
kubectl delete validatingpolicy require-limits
kubectl delete mutatingpolicy add-default-label
kubectl delete ns kyverno-demo
kubectl delete -f https://github.com/kyverno/kyverno/releases/latest/download/install.yaml
```

> Takeaway: admission controllers gate every API write. PSA (LAB074) is the built-in, fixed-profile validator; **Kyverno** adds custom, CEL-based `ValidatingPolicy` (Audit to observe, Deny to block) and `MutatingPolicy` (auto-fix), building on Kubernetes' own admission-policy types, while **Gatekeeper/OPA** does the same in Rego. The safe rollout is always Audit first, read the PolicyReports, then switch to Deny. And remember mutation only applies at admission, to pods created after the policy exists.
