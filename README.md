# Google Cloud VPC Network Peering (GSP193)

In this guided Google Skills lab, I configured IPv4 VPC Network Peering between two temporary Google Cloud projects. I inspected the peering route and verified that a Compute Engine VM in Project B could reach a VM in Project A using its internal IP address.

## Tools & Technologies

| Tool or technology | How I used it |
| --- | --- |
| Google Cloud console | Configured reciprocal VPC peering and checked connection status. |
| Cloud Shell and Google Cloud CLI (`gcloud`) | Created project-scoped resources and inspected the route table. |
| Compute Engine | Used two VM instances as endpoints for the connectivity test. |
| Google Cloud VPC | Configured custom IPv4 subnets, peering and ingress firewall rules. |
| `ping` (ICMP) | Tested reachability from `vm-b` to the internal IPv4 address of `vm-a`. |

## Network architecture

In Google Cloud, VPC networks are global resources, subnets are regional and Compute Engine VM instances are zonal. Each VM in this lab used a subnet in the same region as its zone. [Google Cloud resource scope documentation](https://docs.cloud.google.com/compute/docs/regions-zones/global-regional-zonal-resources)

![Project B VM sends a private ICMP test to the Project A VM over reciprocal VPC peering.](diagrams/network-architecture.svg)

| Resource | Project A | Project B |
| --- | --- | --- |
| Custom VPC network | `network-a` | `network-b` |
| Subnet | `network-a-subnet` | `network-b-subnet` |
| IPv4 subnet range | `10.0.0.0/16` | `10.8.0.0/16` |
| Subnet region | `us-west1` | `us-east4` |
| Compute Engine VM | `vm-a` | `vm-b` |
| VM zone | `us-west1-b` | `us-east4-c` |
| Internal VM address | `10.0.0.2` | `10.8.0.2` |
| Peering connection | `peer-ab` | `peer-ba` |

## Technical skills demonstrated

| Skill | Practical example |
| --- | --- |
| Google Cloud network configuration | Configured custom VPCs, non-overlapping IPv4 subnets and Compute Engine VMs across two projects. |
| Cloud Shell and Google Cloud console | Used `gcloud` with explicit project selection and checked peering status in the console. |
| Routing and connectivity validation | Inspected the peering route and verified private ICMP reachability between the VMs. |
| Firewall configuration and exposure review | Configured SSH and ICMP ingress for the lab and identified the exposure associated with broad source access and external VM IP addresses. |
| Evidence-based troubleshooting | Checked the destination IP, resolved a missing-network checkpoint and interpreted an existing firewall rule response. |

## Implementation

I provisioned custom VPCs, subnets and Compute Engine VMs across the two lab projects. I used explicit project selection in the Google Cloud CLI and configured ingress for SSH and ICMP. I observed the initial peering connection in the **Inactive** state. After configuring the reciprocal connection, I observed **Active** status on the Project B side and verified the route to `10.8.0.0/16` via `peer-ab` in Project A. I left custom route import and export disabled.

## Connectivity validation and troubleshooting

The example destination matched the internal address of `vm-b`, the source VM. I checked the VM configuration, confirmed the internal address of `vm-a` and sent five ICMP echo requests from `vm-b`.

| Measurement | Observed result |
| --- | --- |
| Packets sent | 5 |
| Replies received | 5 |
| Packet loss | 0% |
| Average round-trip time | 59.166 ms |

The result confirmed ICMP reachability from `vm-b` to `vm-a` at the time of the test. TCP and UDP services require their own checks, and assessing the security of the network requires a separate review of access controls and exposure.

When the Project B checkpoint initially reported a missing network, I returned to the setup steps and completed the required resources before configuring the reciprocal peering. A repeated firewall creation command returned `already exists`, which indicated that the rule had already been created.

## Security observations

Both lab VMs received external IP addresses. The lab firewall rules allowed inbound SSH and ICMP from any IPv4 source. In a production design, I would restrict traffic to the required sources and protocols, avoid unnecessary external IP addresses and consider Identity-Aware Proxy for administrative access where appropriate.

## Key lessons learned

- Check the active project before creating resources in a multi-project lab.
- Check both sides of the peering and inspect the subnet route when troubleshooting connectivity.
- Verify the source, destination and protocol before interpreting a connectivity test.
- Review firewall rules separately from routes. A route identifies a path, and ingress rules govern which traffic may use it.

## Verified lab results

| Attempt | Verified observation |
| --- | --- |
| First attempt · 25 November 2026 | The reciprocal peering showed **Active** status. Project A had a route to the Project B subnet. The ICMP test from `vm-b` to `vm-a` returned five replies with 0% packet loss and an average round-trip time of 59.166 ms. |
| Second attempt · 26 November 2026 | I achieved **100/100** on the Google Skills lab assessment. |

I recorded these results during the lab and checked them against the original evidence, which I retain privately.

## Lab reference

[Google Skills · VPC Network Peering (GSP193)](https://www.skills.google/focuses/964?locale=en&parent=catalog&qlcampaign=6s-cloud-25)

### Acknowledgements and Disclaimer

This portfolio documents my personal learning experience and practical skills developed through the Google Skills GSP193 guided hands-on lab.

This independent educational portfolio is not affiliated with, sponsored by or endorsed by Google.

All third-party trademarks and materials remain the property of their respective owners.
