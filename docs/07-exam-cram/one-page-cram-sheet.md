# 📄 AZ-900 One-Page Cram Sheet

> Print this. Read it in the car. Tape it to your bathroom mirror. This is everything critical on a single page.

---

**Cloud = rent IT over internet. CapEx → OpEx. Pay for what you use.**

**Shared Responsibility:** You ALWAYS own: data, accounts, devices. Provider ALWAYS owns: physical DC/network/hosts. IaaS = you manage OS up. PaaS = you manage apps/data. SaaS = you manage data/accounts only.

**Cloud Models:** Public (no CapEx, most scalable) · Private (most control, dedicated) · Hybrid (both combined) · Multi-cloud ≠ hybrid.

**Benefits:** HA (SLA uptime) · Scalability (vertical=bigger, horizontal=more) · Elasticity (auto-scale) · Reliability (recover from failure) · Predictability (performance + cost) · Security · Governance · Manageability (of=auto-scale/templates, in=portal/CLI/API).

**Service Types:** IaaS=VMs · PaaS=App Service/Azure SQL DB · SaaS=M365. More managed → less you do.

**SLAs:** 99.9%=8.7hr/yr · 99.99%=52min/yr. Composite = multiply (always lower). Preview = no SLA.

---

**Regions** = geographic area w/ 1+ DCs. **AZ** = separate DC in region (min 3). **Region pair** = DR pair (300+ mi apart, never both updated). **Sovereign** = Gov (US), China (21Vianet).

**Hierarchy:** MgmtGroup → Subscription → ResourceGroup → Resource. Policies/RBAC inherit ↓. Tags do NOT. Delete RG = delete everything. 1 resource = 1 RG. MgmtGroups nest 6 levels.

**Compute:** VMs (IaaS) · Scale Sets (auto-scale identical VMs) · Avail Sets (fault+update domains) · AVD (multi-session Win10/11) · App Service (PaaS web) · ACI (simple container) · AKS (container orchestration) · Functions (serverless, pay/execution).

**Networking:** VNet (regional, isolated) · Subnet (segment) · Peering (NOT transitive) · VPN Gateway (encrypted OVER internet) · ExpressRoute (private, NOT encrypted) · Azure DNS (hosts records, NOT registrar) · NSG (firewall rules) · Private endpoint (PaaS in VNet).

**Storage:** Blob/Files/Queue/Table/Disk. **Tiers:** Hot→Cool(30d)→Cold(90d)→Archive(180d, OFFLINE). **Redundancy:** LRS(3,1DC) < ZRS(3,3zones) < GRS(6,2regions) < GZRS(6,zones+region). RA-=read secondary. **Tools:** AzCopy(CLI) · StorageExplorer(GUI) · FileSync(on-prem↔Azure). **Migration:** AzMigrate(online) · DataBox(offline physical).

**Identity:** Entra ID (cloud, OAuth) ≠ on-prem AD DS (Kerberos/LDAP). Entra Domain Svc = managed Kerberos/LDAP. SSO · MFA (know+have+are) · Passwordless (Hello/FIDO2/Authenticator). Conditional Access = if-then policies. External: B2B(partners) B2C(customers). RBAC: Owner>Contributor>Reader (additive, inherits ↓).

**Security:** Zero Trust = verify explicitly + least privilege + assume breach. Defense in depth = Physical→Identity→Perimeter→Network→Compute→App→Data. Defender for Cloud = Secure Score + threat protection + multi-cloud.

---

**Cost:** Factors: type, usage, region, egress, subscription. Ingress=free, egress=costs. Pricing Calc=estimate future. TCO Calc=on-prem vs cloud. Cost Mgmt=actual spending. Tags: don't inherit, max 50, enforce w/ Policy.

**Governance:** Policy (what's allowed) ≠ RBAC (who's allowed) ≠ Locks (prevent actions). Lock types: Delete(can modify, can't delete) · ReadOnly(view only, mgmt plane only). Purview = data governance/compliance. Arc = manage non-Azure with Azure tools.

**Tools:** Portal(GUI) · CloudShell(browser CLI) · CLI(az cmd) · PowerShell(Verb-Noun). ALL go through ARM. ARM templates = JSON, declarative, idempotent.

**Monitoring:** Monitor (metrics+logs) · Log Analytics (KQL) · Alerts (conditions→action groups) · App Insights (APM). Advisor: Reliability·Security·Performance·Cost·OpExcellence. Service Health: AzStatus(global) → SvcHealth(yours) → ResourceHealth(specific).

---

**TOP 10 TRAPS:** ①Tags don't inherit ②ExpressRoute not encrypted ③Private cloud can be off-prem ④VNet peering not transitive ⑤Archive is offline ⑥DNS can't buy domains ⑦ReadOnly lock = mgmt plane only ⑧Entra ID ≠ AD DS ⑨Composite SLA always lower ⑩RBAC ≠ Policy ≠ Locks
