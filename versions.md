# Component versions

A single reference for the versions this training pins or relies on, so a refresh is a matter of diffing against "current". **Pinned** = an explicit version is written in a lab (bump it deliberately). **latest** = the lab pulls whatever is current at run time (no edit needed to move forward, but re-test).

_Last reviewed: 2026-08._ Pending upgrades are tracked in [todo.md](todo.md) (notably Cilium 1.19.x -> 1.20).

## Cluster and tooling (LAB000)
| Component | Version | Pinned? | Where | Notes |
|---|---|---|---|---|
| kind (CLI) | v0.32.0 | pinned | `kind_setup.md` | |
| Kubernetes (kind nodes) | kind default | latest | `kind_setup.md` | not pinned; comes from the kind CLI's default node image |
| kubectl | latest stable | latest | `kind_setup.md` | `dl.k8s.io/release/stable.txt` |
| helm | latest | latest | install step | |
| cilium (CLI) | latest stable | latest | `kind_cilium.md` | `cilium-cli/.../stable.txt` |
| Host OS (EC2) | Ubuntu 22.04 | pinned | `kind_setup.md` | AMI via SSM |

## CNI
| Component | Version | Pinned? | Where | Notes |
|---|---|---|---|---|
| Cilium | 1.19.6 | pinned | `kind_cilium.md`, LAB037, LAB065 | upgrade example to 1.19.7 in LAB080; migrate to 1.20 (todo) |
| Calico | v3.32.1 | pinned | `kind_calico.md`, `eks_cluster.md` | Tigera operator (policy-only) on EKS |

## Services and networking
| Component | Version | Pinned? | Where | Notes |
|---|---|---|---|---|
| MetalLB | latest | latest | LAB050 | `metallb-native.yaml` from `main` |
| Gateway API CRDs | v1.5.0 | pinned | LAB065 | standard channel |
| Envoy Gateway | v1.7.3 | pinned | LAB065 | helm OCI chart |

## Policy, security, observability
| Component | Version | Pinned? | Where | Notes |
|---|---|---|---|---|
| Kyverno | latest (tested v1.19.0) | latest | LAB090 | `install.yaml` from `latest`; uses `policies.kyverno.io/v1` (needs 1.19+) |
| metrics-server | latest | latest | LAB085 | `components.yaml` from `latest` |
| Hubble | (bundled with Cilium 1.19.6) | pinned | LAB085 | |

## Cloud clusters (LAB000)
| Component | Version | Pinned? | Where | Notes |
|---|---|---|---|---|
| EKS Kubernetes | 1.36 | pinned | `eks_cluster*.md` | |
| eksctl | latest | latest | `eks_cluster.md` | |
| Terraform | >= 1.3 | pinned (min) | `*_terraform.md` | |
| terraform-aws-modules/eks | ~> 20.0 | pinned | `eks_cluster_terraform.md` | vpc module ~> 5.0 |
| hashicorp/azurerm | ~> 4.0 | pinned | `aks_cluster_terraform.md` | AKS k8s version = provider/portal default |
| hashicorp/google | ~> 6.0 | pinned | `gke_cluster_terraform.md` | GKE k8s version = channel default |

## Container images / charts used in labs
| Image / chart | Tag | Pinned? | Used in |
|---|---|---|---|
| `podinfo/podinfo` (chart) | 6.14.1 (tested) | latest | LAB080 |
| `hashicorp/http-echo` | 1.0 | pinned | LAB063, LAB065 |
| `registry.k8s.io/pause` | 3.9 | pinned | LAB072 (QoS) |
| `nvidia/cuda` | 12.4.0-base-ubuntu22.04 | pinned | LAB037 (GPU example) |
| `nginx` | latest | latest | LAB020/030/040/050/075 |
| `nginx` (unprivileged path) | alpine | latest | LAB061 |
| `busybox` | latest | latest | many (demo pods) |
| `polinux/stress` | latest | latest | LAB072 (cpu/mem demo) |
| `traefik/whoami` | latest | latest | LAB037 |
| `curlimages/curl` | latest | latest | test clients |
| `xxradar/hackon` | latest | latest | LAB075/LAB100 debug client |
| `quay.io/frrouting/frr` | 10.2.1 | pinned | LAB055 (BGP router / NVA stand-in) |
| `nicolaka/netshoot` | latest | latest | LAB055 client |

## Refreshing
1. For **pinned** rows, check upstream for a newer release, bump the number in the listed file, and re-test that lab.
2. For **latest** rows, nothing to edit, but re-run the lab to confirm it still behaves (APIs deprecate, for example Kyverno's `ClusterPolicy` -> `policies.kyverno.io/v1`).
3. Update the "Last reviewed" date above after a pass.
