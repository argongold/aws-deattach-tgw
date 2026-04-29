# Detaching a VPC from a Transit Gateway

When you detach a VPC from a Transit Gateway, AWS performs the following steps:

## 1. API Request & Validation

- You call `DeleteTransitGatewayVpcAttachment` (or use the console/CLI).
- AWS validates the attachment ID exists and is in a valid state (`available`).
- The attachment state transitions to **`deleting`**.

## 2. Route Table Disassociation

- The VPC attachment is disassociated from its associated Transit Gateway route table.
- Any **route table associations** tied to this attachment are removed.
- Any **route propagations** from this attachment into Transit Gateway route tables are withdrawn — routes that were propagated from the VPC's CIDR blocks are deleted from all TGW route tables where propagation was enabled.

## 3. Network Interface Cleanup

- AWS created ENIs (Elastic Network Interfaces) in each subnet you specified during attachment. These ENIs are now **deleted**.
- One ENI per Availability Zone/subnet was created — each is removed.
- The ENIs were owned by the Transit Gateway service and placed in your VPC subnets; their removal frees up the private IP addresses they consumed.

## 4. Routing Cleanup on the VPC Side

- The Transit Gateway **stops being a valid route target** for the VPC's route tables.
- However, **VPC route table entries pointing to the TGW are NOT automatically removed**. They become **blackhole routes** — traffic matching those routes will be dropped silently.
- You must manually clean up any VPC route table entries that referenced the Transit Gateway.

## 5. Security Group / Network ACL References

- Any security group rules that referenced the TGW ENIs no longer have effect since the ENIs are gone.
- Network ACLs on the subnets that hosted the TGW ENIs no longer process TGW traffic.

## 6. Cross-Account Considerations (if applicable)

- If this was a cross-account attachment (shared via RAM), the resource share association is updated.
- The attachment is removed from both the TGW owner's and VPC owner's view.

## 7. State Transition Complete

- The attachment state moves from `deleting` → **`deleted`**.
- The attachment remains visible in API responses briefly (typically a few minutes to hours) before disappearing entirely.

## Key Things to Be Aware Of

- **Blackhole routes**: The most common operational issue. VPC route tables still pointing at the detached TGW will silently drop traffic. Always audit and remove these.
- **No traffic disruption notification**: There's no built-in alarm. Any workloads relying on TGW connectivity will lose reachability immediately once the detach begins.
- **DNS resolution**: If you had DNS support enabled on the attachment, private DNS resolution through the TGW stops working for that VPC.
- **The operation is asynchronous**: The API returns immediately, but the actual cleanup takes seconds to minutes.
