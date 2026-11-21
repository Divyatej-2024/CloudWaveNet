# CloudWaveNet — practical home lab (local-first)

## Goal
Build, test and document a two-branch enterprise network using Cisco Packet Tracer, then optionally validate a separate AWS network baseline with Terraform. This is a learning environment, not a production deployment. **Do not claim tests passed until you run them.**

## What you need
- A laptop/desktop able to run Cisco Packet Tracer (through Cisco Networking Academy)
- A GitHub account and a text editor
- Optional later: Terraform CLI and an AWS account with a budget alert. **No AWS account or paid cloud resource is needed for phase 1.**

## Phase 1 — build the local simulation
1. Open `docs/topology.md` and use its branch LAN and WAN address plan.
2. In Packet Tracer place two branch routers, two switches, one simulated ISP router, and at least one PC per branch. Add wireless access points only after wired connectivity works.
3. Connect each PC to its switch, each switch to its branch router, and both branch routers to the simulated ISP router. Choose appropriate available interfaces.
4. Assign branch router LAN addresses `192.168.10.1/24` and `192.168.20.1/24`; set PCs to `192.168.10.10/24` and `192.168.20.10/24` with their respective gateway addresses.
5. Configure the branch-to-ISP links exactly as in `docs/topology.md`. Configure branch default routes and ISP routes to both branch LANs. Match interface names to your Packet Tracer router models.
6. Check local gateway pings, WAN next-hop pings, then branch-to-branch pings. If a test fails, inspect cable/interface state, IP address, subnet mask and route table before changing the design.
7. Save the actual topology as `simulation/CloudWaveNet-branches.pkt`. A `.pkt` file is **not yet supplied** in this repository merely because this guide exists.

## Phase 2 — service desk and networking evidence
Record at least four troubleshooting tickets using the template below:
- Incorrect IP/subnet or gateway
- Missing route between branches
- Disabled interface or disconnected cable
- DNS resolution failure after adding a DNS server

For each ticket record: symptom, impact, initial hypothesis, commands/screenshots, root cause, fix, retest and resolution. Useful commands include `ipconfig`, `ping`, `tracert`, `show ip interface brief`, and `show ip route` (where supported). Use fictitious users and devices.

## Phase 3 — security checks
- Create a simple asset inventory (router, switch, PC, IP, function).
- Add an access-control rule in the simulation that restricts one **lab-only** flow, then verify both permitted and denied traffic.
- Document why a default-deny rule, network segmentation and least privilege matter.
- Never publish passwords, API keys, private IP-to-person mappings or live company information.

## Phase 4 — optional AWS/Terraform baseline
Read `infra/aws/` and `docs/hybrid-cloud-architecture.md`. Run `terraform fmt -check`, `terraform init -backend=false` and `terraform validate` locally. These do not deploy resources. If you later use a real AWS account, configure MFA, cost alerts and least-privilege credentials, inspect `terraform plan` carefully, and understand that even baseline services can incur charges. Do **not** enable the optional site-to-site VPN without compatible equipment and a cost review. Packet Tracer's Cloud object is not an AWS VPN endpoint.

## Evidence and completion criteria
- [ ] Real `.pkt` file saved under `simulation/`
- [ ] Local gateway and WAN connectivity screenshots saved under `reports/evidence/`
- [ ] Branch-to-branch routing demonstrated with actual test output
- [ ] Four troubleshooting tickets documented with before/after evidence
- [ ] Security rule tested and documented
- [ ] `reports/validation-results.md` updated with honest pass/fail/not-run status
- [ ] Optional Terraform validation results captured (no deployment required)

### Sample ticket template
```markdown
# Ticket CWN-001 — [short symptom]
Date:
Environment: Packet Tracer local simulation
User impact (fictional):
Observed issue:
Diagnostic commands and output:
Root cause:
Resolution:
Retest result:
Evidence file:
Status: Not run / Failed / Passed
```

## CV-ready wording (only after completion)
"Built and troubleshot a two-branch network simulation in Cisco Packet Tracer, configuring IP addressing and static routing, documenting support incidents and recording reproducible connectivity tests." Add AWS/Terraform only if actually validated.
