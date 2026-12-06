# TODO

## After the training
- [ ] Migrate the course clusters from Cilium 1.19.x to **Cilium 1.20** to stay current.
  - 1.20 adds kube-proxy-replacement support for the `trafficDistribution` field (`PreferSameZone` / `PreferSameNode`), which 1.19.x ignored (it only honored the `service.kubernetes.io/topology-mode: Auto` annotation). Still gated behind `loadBalancer.serviceTopology=true`.
  - Re-test LAB037 (traffic locality) thoroughly on 1.20: does `trafficDistribution: PreferSameZone` now keep traffic in-zone on Cilium? Check the no-local-endpoint fallback behavior (see cilium/cilium issues #41022 and #40883).
  - If it works, update LAB037 to prefer the `trafficDistribution` field over the legacy annotation, and add a "Cilium 1.19 vs 1.20" version note.
  - Cross-cluster locality is separate: verify ClusterMesh `service.cilium.io/affinity: local` on global services (`service.cilium.io/global: "true"`).

- [ ] Build a small **custom app container** (Node.js) with a real app and proper health endpoints (`/livez`, `/readyz`, maybe `/startupz`), plus a runtime toggle to flip readiness/liveness on demand (e.g. `POST /toggle/ready`), so we have a clean code -> image -> registry flow.
  - Use this image as "our app" across the labs instead of `nginx`.
  - Rework LAB032 (probes) on top of it: drop the `/healthz` file and `/tmp/alive` file tricks and drive the probes through the app's real endpoints and toggle. Makes the probe demos cleaner and sequential.
  - Build it at the **end of the training**, so we fold in all the gotchas we hit along the way.

## Supply-chain / image security lab (OWASP K8s Top 10 gap, K02)
Our labs cover most of the OWASP Kubernetes Top 10; the clear gap is **K02 supply-chain** (also K10 outdated components, K09 component/CIS hardening are thin). Proposed small lab that closes K02 and reuses LAB090:
- [ ] Stand up a **local registry** (e.g. `registry:2` or a kind-local registry) and push a sample image.
- [ ] **Scan** the image with **Trivy** (`trivy image ...`), show a CVE finding, and the fix (bump base image).
- [ ] **Sign** the image with **cosign** (keyless or key-based) and push the signature.
- [ ] **Verify at admission**: a **Kyverno** policy (LAB090) that rejects unsigned images / images failing the policy, using an `ImageValidatingPolicy` (the `policies.kyverno.io` image-verification type) so only signed images run.
- [ ] Frame it as the full chain: build -> scan -> sign -> admit, pairs with the custom-app and GitOps TODOs.

## Future topics (from Summer Camp 2026 feedback)
Feedback was strongly positive (8/8 "very satisfied", format 5/5). Most-requested additions, roughly by demand:
- [ ] **AI on Kubernetes** (requested most): running AI/LLM workloads on k8s and the security angles.
- [ ] **GitOps + CI/CD** (~1h): Argo CD / Flux and the code -> image -> deploy flow (pairs with the custom-app TODO above and LAB080/LAB090).
- [ ] **Public cloud differences**: short module on how EKS / AKS / GKE differ from vanilla k8s (builds on the LAB000 terraform labs).
- [ ] **Optional capstone**: a short CKS-style challenge to tie the security labs together.

Pacing: the **5 x 3h (slides + hands-on)** format and timing were rated highly and should stay. The only ask was more **review time** between sessions after session 3. Consider optional level grouping (beginner / medium / advanced) and/or a review gap, and keep the recordings available (repeatedly valued).
