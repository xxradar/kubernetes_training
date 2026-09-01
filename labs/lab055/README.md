# LAB055 - External routing with BGP (Cilium + FRR), no node SNAT

On a real network, an external router or NVA (a FortiGate, for example) peers **BGP** with the cluster: it **learns routes** to the pods and LoadBalancer IPs, sees **real pod source IPs** (because the nodes do not SNAT), and does the **perimeter NAT** itself on the way out. This lab reproduces that on a laptop with kind + Cilium's BGP control plane + an **FRR** router container standing in for the NVA.

> **FRR** = **FRRouting** (Free Range Routing), an open-source Linux routing suite (a Quagga fork) that speaks BGP, OSPF, IS-IS, RIP, and more. Here it plays the external router/firewall.

The design has four properties, and we verify each:

- Cilium **advertises** PodCIDR and LoadBalancer IPs to the router over BGP.
- Node **masquerade (SNAT) is OFF**, so a pod's real IP is preserved all the way to the router.
- The **router does the egress NAT** (and is the pods' gateway to the outside).
- **East-west** traffic (pod to pod, pod to service) is untouched, Cilium keeps it local.

> **FRR here is the NVA.** A FortiGate VM on a normal VM network peers exactly the same way; only the L2 wiring differs (see the note at the end).

> **Advanced, optional, standalone.** It builds its **own** kind cluster with a special Cilium config (BGP on, masquerade off), so it does not run on the LAB000 cluster. A Linux host with native Docker is recommended.

> The IPs below (`172.19.0.x` node/kind network, `10.244.0.0/16` pods) are from one test run. **Check your own** with `docker network inspect kind` and `kubectl get nodes -o wide`, and substitute.

## 1. Cluster: no default CNI, no kube-proxy
```
kind create cluster --config bgp-kind.yaml
kubectl get nodes -o wide
```
Note each node's IP on the `kind` docker network and each node's `podCIDR`:
```
kubectl get nodes -o jsonpath='{range .items[*]}{.metadata.name}{"  ip="}{.status.addresses[0].address}{"  pod="}{.spec.podCIDR}{"\n"}{end}'
docker network inspect kind -f '{{range .IPAM.Config}}{{.Subnet}} {{end}}'
```

## 2. Cilium: BGP on, SNAT off, native routing
```
cilium install --version 1.19.6 \
  --set kubeProxyReplacement=true \
  --set bgpControlPlane.enabled=true \
  --set enableIPv4Masquerade=false \
  --set ipam.mode=kubernetes \
  --set routingMode=native \
  --set autoDirectNodeRoutes=true \
  --set ipv4NativeRoutingCIDR=10.244.0.0/16
cilium status --wait
```
Confirm the two settings that make this "real":
```
kubectl -n kube-system exec ds/cilium -c cilium-agent -- cilium-dbg status | grep -iE 'Masquerad|Routing|KubeProxyReplacement'
```
**Expected:** `Masquerading: Disabled`, `Routing: Network: Native`, `KubeProxyReplacement: True`.

## 3. Run the FRR router on the kind network
FRR peers with the nodes and plays the NVA. Give it a fixed IP on the `kind` subnet (adjust to yours):
```
docker run -d --name frr --network kind --ip 172.19.0.100 --privileged \
  -v "$PWD/frr/daemons:/etc/frr/daemons" \
  -v "$PWD/frr/frr.conf:/etc/frr/frr.conf" \
  quay.io/frrouting/frr:10.2.1
```
The stock FRR image is minimal, add the tools it needs to route + NAT + trace, and turn on forwarding and the egress masquerade for the pod CIDR:
```
docker exec frr apk add --no-cache iptables tcpdump
docker exec frr sysctl -w net.ipv4.ip_forward=1
docker exec frr iptables -t nat -A POSTROUTING -s 10.244.0.0/16 ! -d 10.244.0.0/16 -o eth0 -j MASQUERADE
```
`frr.conf` peers with the three node IPs (edit it to match yours) and uses `no bgp ebgp-requires-policy` so the lab does not need route-maps.

## 4. Tell Cilium to peer and advertise
`cilium-bgp.yaml` sets up the peering to FRR (`peerAddress: 172.19.0.100`, adjust) and advertises **PodCIDR** and **LoadBalancer IPs**, plus an LB-IPAM pool:
```
kubectl apply -f cilium-bgp.yaml
```

## 5. Verify the session and the learned routes
```
kubectl -n kube-system exec ds/cilium -c cilium-agent -- cilium-dbg bgp peers
```
**Expected:** `Session: established`. Now look at what FRR learned:
```
docker exec frr vtysh -c 'show ip route bgp'
```
```
B>* 10.244.0.0/24 [20/0] via 172.19.0.8, eth0
B>* 10.244.1.0/24 [20/0] via 172.19.0.7, eth0
B>* 10.244.2.0/24 [20/0] via 172.19.0.6, eth0
```
The router now has a route to every node's pods, one next-hop per node.

## 6. No SNAT: the router sees the real client IP (ingress)
Deploy `whoami` (it echoes the client IP) and a LoadBalancer service, labelled so Cilium advertises it:
```
kubectl create deploy whoami --image=traefik/whoami --replicas=2
kubectl expose deploy whoami --port=80 --type=LoadBalancer --name=whoami-lb
kubectl label svc whoami-lb bgp=advertise --overwrite
kubectl get svc whoami-lb -o wide
```
FRR learns the LoadBalancer `/32` (`docker exec frr vtysh -c 'show ip route bgp'`). Now curl it **from the router**:
```
LBIP=$(kubectl get svc whoami-lb -o jsonpath='{.status.loadBalancer.ingress[0].ip}')
docker exec frr curl -s http://$LBIP/ | grep RemoteAddr
```
**Expected:** `RemoteAddr: 172.19.0.100:...`, the router's **real IP**, not a node IP. With masquerade off, the backend sees the actual client. That is what lets a FortiGate write policy against real source IPs.

## 7. East-west is unaffected
```
kubectl run client --image=nicolaka/netshoot --restart=Never --command -- sleep 3600
kubectl wait --for=condition=Ready pod/client --timeout=60s
kubectl exec client -- sh -c 'curl -s http://whoami-lb/ | grep RemoteAddr'
```
**Expected:** `RemoteAddr: 10.244.x.x`, a **pod** IP. In-cluster traffic never touches the router, Cilium routes PodCIDR and Service traffic locally regardless of the BGP/default-route setup.

## 8. Egress: the router does the NAT
In this topology the nodes' gateway to the outside is the NVA. Cilium's BGP control plane advertises routes but does not install the router's default route into the node kernel, so in kind we point a test destination at FRR by hand (on a real deployment the node's gateway simply **is** the FortiGate). Route `1.1.1.1` via FRR on the client's node, then ping from the pod:
```
CNODE=$(kubectl get pod client -o jsonpath='{.spec.nodeName}')
docker exec $CNODE ip route replace 1.1.1.1/32 via 172.19.0.100
kubectl exec client -- ping -c 3 1.1.1.1
```
Capture on the router while it happens:
```
docker exec -d frr sh -c 'tcpdump -i eth0 -n icmp and host 1.1.1.1 > /tmp/cap.txt 2>&1'
kubectl exec client -- ping -c 3 1.1.1.1 >/dev/null
docker exec frr sh -c 'pkill tcpdump; grep "echo request" /tmp/cap.txt | sed -E "s/^[0-9:.]+ IP //" | sort -u'
```
**Expected:** the same packets, twice, on the router's interface:
```
10.244.2.133 > 1.1.1.1: ICMP echo request ...      # arrives with the real pod IP (no node SNAT)
172.19.0.100 > 1.1.1.1: ICMP echo request ...      # leaves after FRR masqueraded it (the NVA did the NAT)
```
That single capture is the whole point: the node did not SNAT, and the **router** did.

## The same applies to a FortiGate NVA on a VM
The BGP configuration and every behaviour above are identical with a FortiGate. The only difference is the L2 wiring: FRR here is a container on the `kind` docker network, while a FortiGate VM lives on a hypervisor network. To connect them you either bridge the FortiGate VM onto the node network, or run the cluster's nodes as real VMs on the same L2/VLAN as the FortiGate (the cleaner production option). On the FortiGate you configure a BGP neighbour per node (or dynamic neighbours), it learns the PodCIDR and LoadBalancer routes, applies policy to the **real pod IPs**, and does the egress SNAT, exactly as FRR did here.

## Security note: the router can reach pods directly
Advertising **PodCIDR** does more than let the router return egress traffic: it gives the router (and anything it routes for) an L3 route into **every pod IP**, on any port the pod listens on, bypassing Services. That is inherent to this design, with node SNAT off and the NVA doing the NAT, the NVA must be able to reach the pods for the return path. So treat it as two layers: **BGP gives reachability, policy gives control.** The NVA (FortiGate) becomes the inline enforcement point in front of the pods, and you still want a **default-deny NetworkPolicy** on the pods (LAB075) so that even L3-reachable pods only accept the sources and ports you explicitly allow.

## Cleanup
```
docker rm -f frr
kind delete cluster --name bgp
```

> Takeaway: with Cilium's **BGP control plane** the cluster peers with an external router or NVA and advertises **PodCIDR** and **LoadBalancer** routes, and with node **masquerade off** the router sees **real pod source IPs**. The router (FRR here, a FortiGate in production) does the **perimeter NAT** on egress, while **east-west stays local** in Cilium. It is the standard "firewall in front of the cluster" design, reproduced on one host.
