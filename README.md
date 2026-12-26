# cherry servers vps: Full Plan Pricing, Real Billing Costs, and How to Choose the Right Server

Cherry Servers VPS hosting is a good fit if you want hourly billing, fast manual deployments, root access and API-based management. It is less compelling if you expect fully managed support, guaranteed resources on every cheap plan, or a simple refund policy for prepaid terms.

**Disclosure:** I earn a commission if you buy through the links in this article. That does not change the price you pay. My priority is helping you choose a plan you will keep after the first invoice, so I have included the less convenient parts of the billing and refund terms as well as the advertised specifications.

If you already know you want shared resources and a small workload, [👉 open Cherry Servers through my link and select Cloud VPS](https://www.cherryservers.com/?affiliate=0CQVNCGA). Before paying, check the exact configuration, region, billing term and renewal price shown in your order.

## Current virtual server plans and prices

The official overview currently displays five virtual server families. These are the families, not every size within each family: configurations and prices rise as CPU, memory, storage and network allowances increase.

The page also mixes starting hourly prices with fixed-term discounts. Do not multiply a “from” hourly figure by 720 hours and assume that equals the advertised monthly price. The product pages and checkout can show different entry offers, and fixed-term discounts vary by plan.

| Plan family | Advertised starting price and billing | Key specifications and differences | Buy |
| --- | --- | --- | --- |
| **Cloud VPS** — shared resources | From **$0.016/hour**. Fixed-term billing advertised as saving **up to 50%**. The Cloud VPS product page separately quotes plans from **$3.51/month** | Up to 6 vCores, 6 GB RAM; overview lists 4 available regions and 1 TB free traffic. Product page lists 1–6 GB DDR4 RAM, 20–100 GB SSD and 1 Gbps networking | [ View and buy Cloud VPS](https://www.cherryservers.com/?affiliate=0CQVNCGA) |
| **Storage VPS** — shared, storage-oriented | From **$0.035/hour**. Fixed-term savings advertised as **up to 34%** | Up to 8 GB RAM, up to 3 TB HDD and up to 35 TB free monthly traffic; overview lists 1 available region | [ View and buy Storage VPS](https://www.cherryservers.com/?affiliate=0CQVNCGA) |
| **Cloud VDS** — dedicated resources | From **$0.090/hour**. Fixed-term savings advertised as **up to 32%** | Up to 16 vCores at 2.1 GHz, 64 GB RAM and 400 GB NVMe; overview lists 4 regions | [ View and buy Cloud VDS](https://www.cherryservers.com/?affiliate=0CQVNCGA) |
| **Premium VDS** — faster dedicated compute | From **$0.126/hour**. Fixed-term savings advertised as **up to 43%** | Up to 16 vCores at 3.1 GHz, 64 GB RAM and 400 GB NVMe; overview lists 2 regions | [ View and buy Premium VDS](https://www.cherryservers.com/?affiliate=0CQVNCGA) |
| **Performance VDS** — high-frequency compute | From **$0.163/hour**. Fixed-term savings advertised as **up to 47%** | Up to 16 vCores at 4.5 GHz, 64 GB RAM and 800 GB NVMe; overview lists 3 regions | [ View and buy Performance VDS](https://www.cherryservers.com/?affiliate=0CQVNCGA) |

All five overview entries quote approximately **three-minute average deployment**, except that Premium VDS does not repeat that bullet in its summary. The Cloud VPS product page also contains a “5 Minute Deployment” heading while its instructions say deployment takes about three minutes. Treat these figures as provisioning expectations, not a guarantee that your application, DNS and data migration will be ready in three minutes.

### The Cloud VPS sizes with confirmed monthly prices

The Cloud VPS product page explicitly gives these three monthly prices:

| Plan size | CPU and RAM | Monthly price | Approximate cost for seven days on hourly billing* |
| --- | --- | ---: | ---: |
| Entry Cloud VPS | 1 vCore, 1 GB RAM, 20 GB SSD | **$3.51** | **$0.82** |
| Next tier | 2 vCores, 2 GB RAM | **$7.02** | **$1.64** |
| Next tier | 4 vCores, 4 GB RAM | **$10.53** | **$2.46** |

\*The weekly figures are estimates based on hourly billing, not a separate weekly plan or a free trial. Actual charges depend on the hourly rate assigned to the configuration and the number of hours it runs.

Every Cloud VPS plan on the product page includes **1 TB of monthly egress traffic**. Additional traffic is charged **from $0.50/TB**. Ingress, backups, extra IP addresses and other services should not be assumed to be free merely because the server itself is inexpensive.

The product page describes storage as **20–100 GB SSD**, while its feature summary emphasizes SSD storage. Do not confuse this with NVMe, which is specifically advertised for the VDS families.

[👉 Check the live Cloud VPS configurations and start an order](https://www.cherryservers.com/?affiliate=0CQVNCGA)

## VPS or VDS: this distinction matters more than the processor label

Cherry Servers uses KVM virtualization. With a **Cloud VPS or Storage VPS**, physical resources are shared among multiple instances. Your virtual machine remains isolated at the software level, and you get your own operating-system environment, but CPU capacity can still be affected by contention on the underlying host.

With a **VDS**, Cherry Servers allocates a dedicated slice of the physical machine’s resources to your instance. That makes VDS the safer choice when consistent performance matters more than the lowest possible entry price.

A practical way to choose:

- **Cloud VPS:** small websites, development environments, prototypes, VPN or utility services with modest demand, and short-lived tests you can delete after use.
- **Storage VPS:** backups, archives and other capacity-heavy workloads that can tolerate HDD performance. Its large traffic allowance is useful for serving stored data, but its single-region availability is a limitation.
- **Cloud VDS:** busy websites, databases, application backends and production services that need predictable CPU and memory behavior.
- **Premium VDS:** workloads that benefit from its higher advertised clock speed, rather than simply needing more virtual cores.
- **Performance VDS:** latency-sensitive or per-core-sensitive applications where 4.5 GHz-class resources justify paying considerably more.

More vCores do not automatically mean more performance. An application that mainly runs on one thread may benefit more from the higher-frequency VDS than from additional shared cores.

If your workload truly needs exclusive control of physical hardware, neither VPS nor VDS fully replaces a bare-metal server. Cherry Servers sells bare-metal servers separately, but that is a different budget and management decision.

## What you actually get as a customer

These are unmanaged servers with **full root access**. You can connect through SSH or the VNC console, install your own software, change services and configure the firewall. Cherry Servers provides 24/7 technical support by live chat, email and phone, plus product documentation and an account manager. That support should not be confused with someone maintaining your application, patching your operating system or cleaning a compromised website.

The official overview says live chat’s average initial response time is 45 seconds. That is a stated service average, not a promise that every technical problem will be resolved in 45 seconds.

Other useful features include:

- Management through the customer portal, CLI or REST API, with DevOps integrations.
- Private networking options; servers with a preinstalled operating system receive a private VLAN interface and private IP by default.
- Optional floating IPs and DDoS-protected IP addresses.
- Private subnets as an add-on.
- Additional IP addresses for separating services or hosting multiple sites. A VPS can host several domains through Apache, Nginx or another web server, subject to its resource limits.
- Hourly, monthly and fixed-period billing, with hourly use drawing continuously from your prepaid balance.
- Backup storage advertised as expandable up to 2 TB. Treat backup space as an additional product unless your order explicitly includes it.

Available 64-bit operating systems listed on the Cloud VPS page include Ubuntu 20.04, 22.04 and 24.04; Debian 11 and 12; AlmaLinux 8 and 9; Rocky Linux 8 and 9; Fedora 37, 38 and 39; CentOS Stream 9; Alpine Linux 3 and OpenSUSE Leap. Check the order form for your preferred version rather than assuming every image is available in every region.

### Scaling is easy, but not necessarily instantaneous

Cloud VPS can be upgraded through the portal: select the server, open **Actions**, choose **Upgrade**, pick a larger plan and confirm. Cherry Servers warns that the upgrade may take several minutes and advises scheduling downtime and restarting services afterward.

Scale **up** is well documented. Do not assume you can immediately downgrade to a smaller disk or recover unused fixed-term payments if your workload turns out to be smaller than expected.

For short tests, hourly billing is the cleanest approach: create the server, run the test, then delete it. A machine left running continues consuming your prepaid balance even if you are not actively using it.

## Locations: use the order form as the final authority

Cherry Servers’ own pages are not completely consistent about availability. The Cloud VPS product page lists seven deployment locations: **Lithuania, the Netherlands, Sweden, Germany, the United States, Singapore and Japan**. The virtual-server overview says Cloud VPS is available in four regions and lists company data centers in six countries, without Japan in that overview list. Storage VPS and the VDS families also have different region counts.

That does not mean the locations do not exist. It means availability is product-, stock- and configuration-dependent. Choose a region near your users, then verify that it appears for the exact plan you are buying. Latency and cross-border data requirements can matter more than a small price difference.

IPv6 deserves similar caution. Cherry Servers’ pricing FAQ has referred to IPv6 for virtual servers, while its IPv6 documentation has described IPv6 deployment as available only for dedicated bare-metal servers. If IPv6 is a hard requirement, confirm it in the live order configuration or with support **before** funding a large prepaid balance.

## Billing rules you should read before choosing an annual term

Cherry Servers charges against a prepaid team balance. Hourly and spot services draw from it continuously; monthly and annual terms are invoiced in advance. Manual and automatic payments are supported, and the company advertises more than 20 payment options, including cards, PayPal, bank transfer and cryptocurrency.

The payment experience depends on how you pay:

- **Cards and automatic payments**, including card-based auto-recharge, require identity verification through iDenfy.
- **Crypto, PayPal and bank transfer** can generally be used without that card-related verification, but the cheapest servers have an additional condition for new customers paying in crypto. Terms clause 3.3 requires either identity verification or an order/top-up of at least **EUR 100**.
- Invoices are priced in euros at payment. Crypto refunds are calculated using the euro rate on the refund date and can have exchange fees deducted, so you should not expect to receive the same number of coins back.

If you use hourly billing, watch your balance. Cherry Servers sends a notice when the balance covers less than 72 hours, but an unpaid fee can lead to suspension without notice. Auto-recharge is available by card and can be triggered either when the balance falls below a chosen amount or when remaining runtime falls below a chosen number of days.

### Discounts are valuable only if you keep the term

Cherry Servers’ terms describe discounts of **5%, 10% and 15%** for quarterly, semi-annual and annual terms on plans without a separate promotion. Some Cloud VPS plans have larger promotions; the overview’s “save up to” figures are ceilings, not universal discounts.

Two clauses offset the appeal of a very cheap annual plan:

1. If you cancel a discounted fixed term early, the discount can be withdrawn. You then owe the undiscounted price for the whole period.
2. Unused prepaid time is not refunded under the general terms.

That makes “annual billing saves money” true only for a workload you expect to run for the full term. For a new project, buy a month or use hourly billing first. Measure CPU saturation, memory pressure, disk usage and traffic, then commit once you know the correct size.

### The 15-day refund is not a universal free trial

There is no standard, no-conditions trial established by the official material reviewed here. You can request a refund for an order within **15 days of placing it**, provided you have not breached the terms. Cherry Servers states that payment is made within seven days.

Refunds can exclude setup fees, non-standard hardware fitted at your request and third-party licenses. They are not a clean way to exit a discounted fixed term after the refund window, particularly given the early-cancellation and unused-time rules.

Billing disputes must be raised in writing within **15 days of the invoice date**. Less obvious account terms also matter if you keep a balance lying around: after six months of inactivity, a balance of EUR 5 or less can be reduced by EUR 2 per month until it reaches zero. Late payments can carry interest of **0.02% per day**.

[👉 Review the live plan and billing term at Cherry Servers before paying](https://www.cherryservers.com/?affiliate=0CQVNCGA)

## Security, DDoS protection and backups

Each VPS is separated from its neighbors by the KVM virtualization layer. Isolation reduces risk compared with basic shared hosting, but it does not make an unmanaged server self-securing. You still need to patch the operating system, restrict SSH access, close unused ports and services, configure a firewall and monitor logs.

Cherry Servers includes basic DDoS filtering at no extra charge and provides 24/7 network monitoring. Higher-level or dedicated DDoS-protected IPs are available as add-ons. A published independent review describes an important limitation: instead of only filtering malicious traffic, abnormal traffic can sometimes lead to **null routing**, which blocks traffic to the address altogether. That can stop an attack from consuming your network resources, but it also takes your service offline. Sites that must remain reachable during an attack should investigate the protected-IP options rather than relying on the default protection.

For backups, distinguish three things:

- Additional backup storage space advertised as a paid addition.
- Network backup storage options that may require manual configuration.
- Automated VM backup functionality, whose regional availability and pricing should be checked separately.

Do not treat snapshots or automated backups as a standard inclusion on every VPS. Keep at least one copy outside the same server and, ideally, outside the same provider region. A backup stored on the machine you are restoring will not protect you from host loss, accidental deletion or a compromised root account.

## How the price compares with a low-cost alternative

A simple $/GB-RAM comparison makes Cherry Servers look mediocre. Its **$7.02/month** Cloud VPS 2 price buys 2 vCores, 2 GB RAM and 40 GB SSD on the configuration reviewed by Cybernews. Hostinger’s advertised KVM 1 entry at **$6.49/month** in that comparison offered 1 vCPU, 4 GB RAM and 50 GB NVMe.

The difference is in what you are optimizing for:

- Hostinger’s configuration offers more RAM and NVMe storage for less, and will suit a small site whose main constraint is memory.
- Cherry Servers’ configuration offers twice the stated CPU cores, supports short hourly commitments, and has a plain monthly price without requiring a two-year subscription.
- The $6.49 comparison price was tied to a longer subscription and was expected to renew higher. Cherry Servers’ monthly price is less dependent on a long initial commitment.

If you want the cheapest RAM-heavy server for two years and are comfortable with renewal pricing, the competitor can be the better buy. If you want to test hourly, need two vCores on a small budget, or prefer a monthly term without a renewal-price surprise, Cherry Servers is the more flexible choice. Neither company’s cheap shared plan is a substitute for dedicated VDS resources under sustained load.

## Who should buy, and which plan to start with

**Buy Cloud VPS on an hourly or monthly term** if you are deploying a small website, a development environment or a test service and can handle Linux administration yourself. The $3.51 entry size is suitable for lightweight tasks, not a memory-hungry application stack with a large database. For a modest WordPress site or small application, measure rather than automatically choosing either the smallest or largest plan.

**Choose Cloud VDS instead of adding shared vCores** if slow response times would cost you money, if a database is sensitive to CPU contention, or if you need consistent performance for paying customers. Moving from shared VPS to VDS is often a better reliability decision than buying a larger shared VPS.

**Choose Storage VPS only after checking region and disk needs.** Its large storage and traffic allowances are distinctive, but HDD storage and limited regional availability rule it out for some workloads.

**Skip Cherry Servers VPS** if you want managed application administration, a guaranteed mainstream IPv6 configuration without checking first, automatic backups included in the base price, or complete freedom to cancel a discounted annual term early. A simpler managed host may cost more and save you considerable administration time.

My default recommendation is therefore conservative: start with hourly or monthly billing, select the smallest configuration that comfortably fits your workload, and keep your own off-server backups. Upgrade after measurement. Commit to a discounted term only when both your resource needs and your billing expectations are settled.

[👉 Go to Cherry Servers, choose your configuration and check the final order total](https://www.cherryservers.com/?affiliate=0CQVNCGA)
