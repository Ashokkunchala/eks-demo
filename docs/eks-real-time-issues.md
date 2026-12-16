# Real-time EKS issues, with the proof

Every scenario here follows the same shape: **what you see → the exact error text → the commands that surface it → the output that tells you which cause it is → the fix → how you prove it is fixed**.

Nothing in this file is a definition. If a scenario needs a live cluster it says so, and where it does not, there is a way to reproduce it locally with kind or minikube and the expected output is printed so the proof is still there.

```bash
# the four commands that open almost every incident
kubectl get pods -A -o wide | grep -v Running
kubectl get nodes -o wide
kubectl get events -A --sort-by=.lastTimestamp | tail -30
kubectl describe pod <pod> -n <ns>
```

| # | Scenario | Needs a cluster |
| --- | --- | --- |
| 1 | Pods Pending: capacity, taints, subnet IPs | yes (kind works for capacity and taints) |
| 2 | ImagePullBackOff from ECR | yes |
| 3 | CrashLoopBackOff | yes (kind works) |
| 4 | OOMKilled | yes (kind works) |
| 5 | Node NotReady | yes |
| 6 | CNI IP exhaustion | yes |
| 7 | Pod Identity / IRSA AccessDenied | yes |
| 8 | Ingress 504 | yes |
| 9 | EBS volume in the wrong AZ | yes |
| 10 | Node group upgrade will not drain | yes |
| 11 | DNS 5-second timeouts | yes (kind works) |
| 12 | HPA stuck at `<unknown>` | yes (kind works) |

---

## 1. Pods Pending — three different causes, one status

**What you see:** pods stay `Pending`, no restarts, no logs.

```bash
kubectl get pods -n <ns>
# NAME      READY   STATUS    RESTARTS   AGE
# api-0/1   0/1     Pending   0          4m
```

**The discriminating command:**

```bash
kubectl describe pod api-0 -n <ns> | sed -n '/Events:/,$p'
```

Three different event lines, three different fixes:

**(a) Capacity — the scheduler could not fit it**

```
Warning  FailedScheduling  0/3 nodes are available: 3 Insufficient cpu.
         preemption: 0/3 nodes are available: 3 No preemption victims found for incoming pod.
```

Check what is actually requested versus what the node has:

```bash
kubectl get pod api-0 -n <ns> -o jsonpath='{.spec.containers[*].resources.requests}'; echo
kubectl describe node | grep -A6 'Allocated resources'
```

Fix now: lower the request if it is unrealistic, or scale the node group. Fix properly: the request should come from observed usage, and the node group should have headroom for one node failure. Proof: `kubectl get pods` shows Running and `kubectl describe node` shows the allocation has room.

**(b) Taint — the node refused it**

```
Warning  FailedScheduling  0/3 nodes are available: 3 node(s) had untolerated taint {dedicated: gpu}.
```

```bash
kubectl get nodes -o custom-columns=NAME:.metadata.name,TAINTS:.spec.taints
```

Fix: add the matching toleration **only if this workload belongs on that node**, otherwise remove the taint. A toleration added to make a pod schedule is how a GPU node ends up running a cron job.

**(c) No IPs left in the subnet** — the scheduler thinks it fits, but the CNI cannot give it an address. This one shows up in the pod events, not in FailedScheduling:

```
Warning  FailedCreatePodSandBox  Failed to create pod sandbox:
         plugin type="vpc-cni" ... failed to assign an IP address to container
```

That is scenario 6. Do not stop at `Pending`; read the event.

**Interview line:** "Pending is a scheduling verdict, not a cause. The event line is the cause, and there are three families: capacity, constraints, and the CNI."

---

## 2. ImagePullBackOff — ECR is a permissions problem more often than a typo

**What you see:**

```bash
kubectl get pods -n <ns>
# api-7c9f   0/1   ImagePullBackOff   0   2m
```

**The error text:**

```bash
kubectl describe pod api-7c9f -n <ns> | sed -n '/Events:/,$p'
```

```
Failed to pull image "123456789012.dkr.ecr.ap-south-1.amazonaws.com/api:v42":
rpc error: code = Unknown desc = failed to pull and unpack image:
failed to resolve reference ".../api:v42": pull access denied,
repository does not exist or may require authorization: authorization failed
```

Read the last clause, it splits the causes:

- `no basic auth credentials` or `401 Unauthorized` → the node or pod has no permission to ECR.
- `repository does not exist` → the repo name is wrong, or it is in a different region/account than the image URI says.
- `manifest unknown` → the tag does not exist. Check the tag the pipeline actually pushed, not the tag in the manifest.

**Commands that settle it:**

```bash
aws ecr describe-images --repository-name api --image-ids imageTag=v42 --region ap-south-1
kubectl get node <node> -o jsonpath='{.status.nodeInfo.kubeletVersion}'; echo
aws ec2 describe-instance-attribute --instance-id <id> --attribute iamInstanceProfile
```

If the node role has no ECR pull permissions and the pod has no Pod Identity, the pull fails exactly this way. On a private-subnet node without a NAT gateway, the pull also fails, but the error is a timeout rather than an auth error — that distinction is the fastest way to tell a permissions problem from a network path problem.

**Fix:** grant pull to the identity that should have it. If the workload runs in a private subnet, add the ECR and S3 VPC endpoints so the pull does not depend on NAT.

**Proof:**

```bash
kubectl get pods -n <ns>
# api-7c9f   1/1   Running   0   45s
kubectl describe pod api-7c9f -n <ns> | grep -i 'Successfully pulled image'
```

---

## 3. CrashLoopBackOff — the exit code is the diagnosis

**What you see:** `CrashLoopBackOff` with a growing restart count and back-off that doubles.

**The two commands, in this order:**

```bash
kubectl describe pod api-7c9f -n <ns> | sed -n '/Last State/,$p'
kubectl logs api-7c9f -n <ns> --previous
```

`--previous` matters: the current container is the one that has already died, and its log is empty by definition.

**Read the exit code:**

| Exit code | Meaning | Where to look |
| --- | --- | --- |
| 1 | The app itself failed | the log, then its config |
| 137 | Killed — OOM or SIGKILL | scenario 4, memory limit |
| 143 | SIGTERM | liveness probe killing a slow starter, or a deployment terminating it |
| 127 | Command not found | wrong entrypoint, or a shell form of CMD in a slim image |

Probe-caused restarts are the ones that look like crashes and are not:

```
Warning  Unhealthy  Liveness probe failed: HTTP probe failed with statuscode: 503
Normal   Killing    Container api failed liveness probe, will be restarted
```

Fix: liveness should check the process, not its dependencies. Add a `startupProbe` so a slow boot does not get killed, and raise `initialDelaySeconds`/`failureThreshold` to match real boot time.

**Proof:**

```bash
kubectl get pod api-7c9f -n <ns> -o jsonpath='{.status.containerStatuses[0].restartCount}'; echo
# stable across a 10-minute watch
kubectl get events -n <ns> --field-selector involvedObject.name=api-7c9f --sort-by=.lastTimestamp
# no new Unhealthy or Killing events
```

---

## 4. OOMKilled — exit 137, and the difference between working set and RSS

**What you see:** restarts with `OOMKilled`, often only under load.

```bash
kubectl describe pod api-7c9f -n <ns> | grep -A3 'Last State'
# Last State:  Terminated
#   Reason:    OOMKilled
#   Exit Code: 137
```

**Commands:**

```bash
kubectl top pod -n <ns> --containers
kubectl get pod api-7c9f -n <ns> -o jsonpath='{.spec.containers[0].resources.limits.memory}'; echo
```

The number that matters is the **working set** against the limit, not the RSS at idle. A Java or Go service that idles at 300 MiB will still be killed at a 512 MiB limit under load, because the working set is what the kernel counts and it includes page cache the container touched.

**Discriminate OOMKilled from an external kill:** OOMKilled with exit 137 comes from the cgroup; SIGKILL from a node under memory pressure shows as `Evicted` on the pod, not `OOMKilled` on the container. Those are different fixes.

**Fix now:** raise the memory limit to the observed p95 working set plus headroom. **Fix properly:** find out why the working set grows — an unbounded cache, a leak, or a batch job sharing the pod — and set the request from p95 so the scheduler places it honestly. A limit set to the request with no headroom turns a memory spike into a restart.

**Proof:**

```bash
kubectl get pods -n <ns> -w    # restart count stays flat through a load test
kubectl top pod -n <ns>        # working set sits below the limit with margin
```

---

## 5. Node NotReady — the node stopped talking, and everything on it is now a ghost

**What you see:**

```bash
kubectl get nodes
# ip-10-0-2-14   NotReady   <none>   47m   v1.30.4-eks-...
```

Pods on that node keep showing `Running` for a while, which is the trap: they are not serving.

**Commands:**

```bash
kubectl describe node ip-10-0-2-14 | sed -n '/Conditions:/,/Addresses:/p'
aws ec2 describe-instance-status --instance-ids <id> --include-all-instances
```

**Read the condition, it names the cause:**

```
Type             Status  Reason
MemoryPressure   True    KubeletHasInsufficientMemory
DiskPressure     True    KubeletHasDiskPressure
Ready            False   Kubelet stopped posting node status.
```

- `Kubelet stopped posting node status` → the kubelet is dead or the node cannot reach the API server. Check `aws ec2 describe-instance-status`: `StatusCheckFailed_Instance` is the VM itself, `StatusCheckFailed_System` is the host, which only a stop/start fixes.
- `DiskPressure` → container logs or images filled the volume. Look for evictions: `kubectl get pods -A --field-selector status.phase=Failed` and the event `The node was low on resource: ephemeral-storage`.
- `MemoryPressure` → the node is evicting. Evicted pods show `Status: Failed`, `Reason: Evicted`, and the restart count does not increase, which is how you tell eviction from a crash.

**Fix now:** cordon and drain the node, let the workloads reschedule, and replace the node if the kubelet will not recover. **Fix properly:** kubelet log rotation and image garbage-collection thresholds, `ephemeral-storage` requests on pods that write, and an alert on node disk at 80 percent so you hear about it before the kubelet evicts.

**Proof:**

```bash
kubectl get nodes                      # Ready, and stays Ready for a full scrape interval
kubectl get pods -A -o wide --field-selector spec.nodeName=ip-10-0-2-14   # empty or only DaemonSets
```

---

## 6. CNI IP exhaustion — the pod is Pending and the scheduler is innocent

**What you see:** pods Pending with no `Insufficient cpu` in the events.

```bash
kubectl describe pod api-0 -n <ns> | sed -n '/Events:/,$p'
```

```
Warning  FailedCreatePodSandBox  Failed to create pod sandbox:
         rpc error: ... plugin type="vpc-cni" failed (add):
         failed to assign an IP address to container
```

**Commands:**

```bash
kubectl logs -n kube-system -l k8s-app=aws-node --tail=40 | grep -i 'ip address\|InsufficientFreeAddresses'
kubectl get nodes -o json | jq -r '.items[] | "\(.metadata.name) pods=\(.status.allocatable.pods)"'
kubectl get pods -A -o wide --no-headers | wc -l
aws ec2 describe-subnets --subnet-ids <id> --query 'Subnets[].AvailableIpAddressCount'
```

The two ceilings are different and both bite:

- **Per node:** the ENI limit of the instance type. A `t3.medium` allocates 17 pods, and `kubectl describe node` shows that number as `pods`. A node with free CPU and a full pod count cannot take another pod.
- **Per subnet:** with the AWS VPC CNI each pod takes a real VPC IP. `AvailableIpAddressCount` near zero means new pods cannot get an address even on an empty node.

**Fix now:** scale out to nodes in a subnet with space, or free IPs. **Fix properly:** enable prefix delegation (`ENABLE_PREFIX_DELEGATION=true` on the VPC CNI add-on) so each ENI hands out /28 prefixes instead of single IPs, size node subnets at /22 or larger, and alert on `AvailableIpAddressCount` per subnet rather than on the cluster.

**Proof:**

```bash
kubectl get pods -n <ns>                      # Running
aws ec2 describe-subnets --subnet-ids <id> --query 'Subnets[].AvailableIpAddressCount'
# comfortably above zero, and the CNI log has no new assign failures
```

---

## 7. Pod Identity / IRSA AccessDenied — the pod is not who it thinks it is

**What you see:** the app logs an AWS error, not a Kubernetes error. The pod is Running and healthy.

```
An error occurred (AccessDenied) when calling the GetObject operation:
User: arn:aws:sts::123456789012:assumed-role/eks-nodegroup-role/i-0abc... is not authorized
to perform: s3:GetObject on resource: arn:aws:s3:::my-bucket/key
```

That user ARN is the whole diagnosis: `eks-nodegroup-role` means **the pod is using the node role**, so the association is not being applied at all.

**Commands:**

```bash
kubectl exec -it api-7c9f -n <ns> -- env | grep -E 'AWS_ROLE_ARN|AWS_WEB_IDENTITY_TOKEN_FILE|AWS_CONTAINER_CREDENTIALS'
kubectl exec -it api-7c9f -n <ns> -- aws sts get-caller-identity
kubectl describe sa api-sa -n <ns> | grep -i 'role-arn\|Annotations'
aws eks list-pod-identity-associations --cluster-name <cluster> --region <region>
```

The failure modes, in the order they actually happen:

1. The service account is not the one the pod uses (`serviceAccountName` mismatch). `get-caller-identity` shows the node role, and nothing else in the pod is wrong.
2. The association exists but the role trust policy is wrong. For Pod Identity the trust is `pods.eks.amazonaws.com`; for IRSA it is the OIDC provider with the condition `...:sub` equal to `system:serviceaccount:<ns>:<sa>`. A typo in namespace is the most common single cause.
3. The role policy is right but scoped to the wrong resource ARN, including the region.
4. The pod was created before the association existed. Pod Identity is injected at admission, so existing pods do not pick it up: restart the deployment.

**Fix:** correct the association or trust, then `kubectl rollout restart deploy/api -n <ns>`.

**Proof:**

```bash
kubectl exec -it <new-pod> -n <ns> -- aws sts get-caller-identity
# Arn: arn:aws:sts::123456789012:assumed-role/<pod-identity-role>/...
# not the node group role
```

---

## 8. Ingress 504 — the load balancer waited and the backend did not answer

**What you see:** users get `504 Gateway Timeout`; pods are Running and healthy-looking.

**Commands, in this order:**

```bash
kubectl get ingress -n <ns> -o wide
kubectl get endpointslices -n <ns> -l kubernetes.io/service-name=api
aws elbv2 describe-target-health --target-group-arn <arn>
kubectl logs -n kube-system deploy/aws-load-balancer-controller --tail=50
```

**Read the target health state:**

| State | Meaning | Usual cause |
| --- | --- | --- |
| `healthy` | registered and passing | the 504 is the app being slow, not the network |
| `Target.FailedHealthChecks` | health check path or port wrong | wrong `healthcheck-path`, or the app returns 404 on it |
| `Target.Timeout` | the health check got no response | security group blocking the ALB → node port, or the app not listening on the container port |
| `Target.NotInService` | drained or deregistering | a rollout in progress |

Then the two silent causes:

- **Idle timeout.** ALB default is 60 seconds. A backend that takes 90 seconds returns 504 with the target `healthy`. Proof is in the ALB access log: `target_status_code: -` and `elb_status_code: 504` with `request_processing_time` around the idle timeout.
- **Security group path.** The ALB security group must reach the node or pod on the target port. `Target.Timeout` with pods healthy on `kubectl` is almost always this.

**Proof:**

```bash
curl -sS -o /dev/null -w '%{http_code} %{time_total}s\n' https://<host>/health
aws elbv2 describe-target-health --target-group-arn <arn> --query 'TargetHealthDescriptions[].TargetHealth.State'
# 200, well under the idle timeout; all targets healthy
```

---

## 9. EBS volume in the wrong AZ — the pod cannot be placed and nothing looks broken

**What you see:** a stateful pod stays `Pending` even though the node group has room.

```bash
kubectl describe pod db-0 -n <ns> | sed -n '/Events:/,$p'
```

```
Warning  FailedScheduling  0/3 nodes are available:
         3 node(s) had volume node affinity conflict.
```

or, when the volume is attached elsewhere:

```
Warning  FailedAttachVolume  Multi-Attach error for volume "pvc-3f2a..."
         Volume is already exclusively attached to one node and can't be attached to another
```

**Commands:**

```bash
kubectl get pv <pv> -o jsonpath='{.spec.nodeAffinity.required.nodeSelectorTerms}'; echo
kubectl get pv <pv> -o jsonpath='{.spec.claimRef.namespace}/{.spec.claimRef.name}'; echo
kubectl get pvc -n <ns>
kubectl get nodes -L topology.kubernetes.io/zone
```

The EBS CSI driver creates the volume in one availability zone and records that zone in the PV's node affinity. The pod can then only ever run in that zone. If the node group scales into another AZ, or the original node is gone and the replacement lands elsewhere, the pod is unschedulable — and the scheduler says so plainly, which is why this one is easy once you look at the PV instead of the Deployment.

**Fix now:** get a node into that zone (scale the node group's AZ, or add a one-off node), or restore the data into a new volume in the zone you want. **Fix properly:** use a StorageClass with `volumeBindingMode: WaitForFirstConsumer` so the volume is created in the zone where the pod is actually scheduled, and keep stateful workloads on a node group pinned per AZ.

**Proof:**

```bash
kubectl get pod db-0 -n <ns> -o wide     # Running, node in the volume's zone
kubectl get pv <pv> -o jsonpath='{.spec.nodeAffinity.required.nodeSelectorTerms[0].matchExpressions[0].values}'; echo
```

---

## 10. Node group upgrade will not drain — the PDB is doing its job and blocking yours

**What you see:** the managed node group update sits at "Draining" and never progresses, or `kubectl drain` loops:

```
error when evicting pods/"api-7c9f" -n "prod" (will retry after 5s):
Cannot evict pod as it would violate the pod's disruption budget.
```

**Commands:**

```bash
kubectl get pdb -A
# NAME       MIN AVAILABLE   MAX UNAVAILABLE   ALLOWED DISRUPTIONS   AGE
# api-pdb    2               N/A               0                     96d
kubectl get deploy api -n prod
# READY 1/1
```

`ALLOWED DISRUPTIONS 0` with a single replica is a deadlock: the PDB says "never fewer than 2", the Deployment only ever has 1, so eviction is refused forever. The same happens with `maxUnavailable: 0`.

The other three blockers, all visible in the drain output:

- Bare pods (not owned by a controller) → `--force` after confirming they can be lost.
- DaemonSets → `--ignore-daemonsets`, they are supposed to be there.
- Local storage → `--delete-emptydir-data` only if the data is genuinely disposable.

**Fix:** raise replicas above the PDB floor before the upgrade, or correct the PDB to match the real replica count. Do not delete the PDB to get the upgrade through: that is choosing an outage now to avoid an outage later.

**Proof:**

```bash
kubectl get pdb -A          # ALLOWED DISRUPTIONS at least 1
kubectl get nodes           # new nodes Ready, old ones gone
aws eks describe-nodegroup --cluster-name <cluster> --nodegroup-name <ng> --query 'nodegroup.status'
# ACTIVE
```

---

## 11. DNS 5-second timeouts — the classic EKS mystery

**What you see:** every request that resolves a service name takes almost exactly 5 seconds, then succeeds. Nothing is down.

```
dial tcp: lookup api.prod.svc.cluster.local on 10.100.0.10:53:
read udp 10.0.3.41:41288->10.100.0.10:53: i/o timeout
```

**Commands:**

```bash
kubectl exec -it <pod> -n <ns> -- cat /etc/resolv.conf
kubectl exec -it <pod> -n <ns> -- time nslookup api.prod.svc.cluster.local
kubectl logs -n kube-system -l k8s-app=kube-dns --tail=50
kubectl get nodes -o wide   # then on the node:
# cat /proc/sys/net/netfilter/nf_conntrack_count
# cat /proc/sys/net/netfilter/nf_conntrack_max
```

The cause is usually not CoreDNS being down, it is UDP conntrack entries racing: the DNS query leaves, the entry is dropped or reused, the reply arrives for a flow that no longer exists, and the client waits the resolver's 5-second timeout and retries. `nf_conntrack_count` close to `nf_conntrack_max` is the proof.

**Fix now:** restart or scale CoreDNS, and confirm it is not being evicted for memory. **Fix properly:** NodeLocal DNSCache on each node, conntrack table sizing on the node AMI, CoreDNS resource requests plus anti-affinity so two replicas never share a node, and application-side DNS caching so the query rate drops.

**Proof:**

```bash
kubectl exec -it <pod> -n <ns> -- time nslookup api.prod.svc.cluster.local
# real 0m0.0xxs, consistently, not 5.0xx
```

---

## 12. HPA stuck at `<unknown>` — metrics, or the missing request

**What you see:**

```bash
kubectl get hpa -n <ns>
# NAME   REFERENCE        TARGETS         MINPODS  MAXPODS  REPLICAS
# api    Deployment/api   <unknown>/70%   2        10       2
```

**Commands:**

```bash
kubectl describe hpa api -n <ns> | sed -n '/Events:/,$p'
# failed to get cpu utilization: unable to get metrics for resource cpu:
#   no metrics returned from resource metrics API
kubectl top pods -n <ns>
kubectl get apiservice v1beta1.metrics.k8s.io -o jsonpath='{.status.conditions}'; echo
```

Two causes, and they look identical from the HPA:

1. **No metrics server** (or it is unhealthy). `kubectl top pods` fails the same way. On EKS this is the metrics-server add-on, or the community chart, and the fix is installing it — not restarting the HPA.
2. **No CPU request on the containers.** HPA computes a percentage *of the request*. No request, no denominator, so the value is unknown forever, and no error is logged because nothing is wrong with the metrics pipeline.

**Proof:**

```bash
kubectl get hpa -n <ns>
# TARGETS 34%/70%, and REPLICAS moves under a load test
kubectl get hpa api -n <ns> -w    # scale-up event visible, then a stable scale-down after the window
```

---

## How to use this file

Do not memorise the fixes. Memorise the **discriminator** for each one — the single line of output that separates two causes that look the same:

| Looks the same | The line that separates them |
| --- | --- |
| Pending: capacity vs CNI | `Insufficient cpu` in the event vs `failed to assign an IP address` in the pod sandbox event |
| CrashLoop vs eviction | restart count rising with `OOMKilled`/exit 1 vs `Status: Failed, Reason: Evicted` with no restart |
| AccessDenied: wrong identity vs wrong policy | `get-caller-identity` shows the node role vs the pod role |
| 504: slow app vs network path | target health `healthy` with a slow response vs `Target.Timeout` |
| DNS slow vs DNS broken | 5.0 seconds then success vs `NXDOMAIN` or total failure |

That table is the interview answer, and it is also the on-call answer: name the discriminator, then run the command that reads it.
