# k3s-WoL

Deploys the restricted GoWakeOnLan service into the `default` namespace. The
single replica is pinned to `k3s-worker-03` (`192.168.50.223`); it is not
scheduled on worker-02, which is reserved for image promotion/egress, or on
`arch.home`, which is the machine being woken.

The application uses `hostNetwork` so it sends from the node's network stack.
It sends a unicast UDP/9 magic packet to Arch at `192.168.0.13` for the only
allowed target MAC `f4:e9:d4:bd:50:92`. The HTTP API is available at
`http://192.168.50.223:30880/wol`. It accepts requests only from Home Assistant
(`192.168.60.224/32`) and only for that MAC. There is no runtime internet
dependency.

## Image

Build the image from `/var/Projects/GoWakeOnLan` with its documented build
script. Publish the locally built archive to
`192.168.50.222:32050/wol/wakeonlan` using the approved image-registry
credentials/CA workflow, then replace the digest placeholder in
`wol-deployment.yaml` with the returned immutable `@sha256:` digest. Do not use
a mutable tag in the Deployment.

The destination is unicast because a limited or subnet broadcast from
worker-03 stays on the Services VLAN and cannot wake a host on the LAN. The
narrow firewall passes are applied as logged floating quick rules:

- Home Assistant `192.168.60.224/32` → worker-03 `192.168.50.223/32`, TCP/30880; tracker `1798214071` (current API ID `218`).
- worker-03 `192.168.50.223/32` → Arch `192.168.0.13/32`, UDP/9; tracker `1798214072` (current API ID `219`).

After applying the rules, HA's read-only `/healthz` call and one `/wol` POST
returned HTTP 204. pfSense counters recorded the TCP and UDP passes, and Arch
remained reachable. The packet was sent while Arch was online; a powered-off
wake cycle was not performed. Do not enable subnet-directed broadcasts.

The existing DHCP mapping already binds `192.168.0.13` to the configured MAC,
but `arp_table_static_entry` is currently false. The DHCP API reported
`applied: false` before this task, so the requested static-ARP change was not
applied: doing so would also apply unrelated pending DHCP configuration. The
test succeeded with a live dynamic ARP entry. For reliable waking after that
entry expires, first resolve the pre-existing DHCP apply state, then enable and
verify static ARP on the existing mapping.
## Apply and verify

```sh
kubectl apply --dry-run=server -k .
kubectl apply -k .
kubectl rollout status deployment/wol --timeout=120s
kubectl get pod -l app.kubernetes.io/name=wol -o wide
kubectl get endpointslice -l kubernetes.io/service-name=wol
```

The pod must remain on `k3s-worker-03`. Check `/healthz` for process health;
then test the HA REST call after both narrow firewall paths are verified.
