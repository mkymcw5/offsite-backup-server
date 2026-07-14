# The Complete Guide to Setting Up an Offsite Backup Server: How Does 3-2-1 Backup Work? Which Is Better — Cloud, Dedicated Server, or Storage Node? How Much Does Offsite Backup Cost? (With GTHost Plan Comparison and Pricing Breakdown)

If you have ever lost a hard drive without a recent backup, you already understand why the words "offsite backup server" keep popping up in every serious IT conversation. Local backups are great until the building floods, the wiring catches fire, or a ransomware strain encrypts every machine on the LAN in a single afternoon. At that point, the only thing standing between your business and a very bad Monday is a copy of your data sitting somewhere else — ideally on hardware you control, in a data center you trust, with bandwidth that does not charge you per gigabyte when you need to restore.

This guide walks through what an offsite backup server actually is, why the 3-2-1 rule still matters, how the major deployment styles compare, and how a provider like GTHost fits into the picture with its Storage Nodes and instant dedicated servers. We will look at pricing, plan configurations, security considerations, and real-world use cases — without the marketing fluff. If you want to skip straight to deploying something today, you can 👉 [get started with GTHost here](https://bit.ly/GthOst).

## What Is an Offsite Backup Server, Really?

An offsite backup server is exactly what it sounds like: a server, located somewhere other than your primary site, that holds copies of your data so you can recover it after a local disaster. The "server" part is the important distinction. We are not talking about a consumer cloud sync folder that mirrors whatever happens to be on your desktop. We are talking about a machine — physical or virtual — that you can configure, schedule, encrypt, and restore from on your own terms.

The reason people graduate from cloud-sync services to a real offsite backup server usually comes down to three things:

- **Control.** You decide retention policies, encryption keys, snapshot frequency, and who gets access. No vendor lock-in, no surprise changes to a consumer product's terms of service.
- **Cost predictability at scale.** Once you pass a few terabytes, object-storage egress fees and per-GB pricing start to look ugly. A flat-rate dedicated server or storage node with unmetered internal traffic behaves more like a fixed cost.
- **Recovery speed.** Restoring 30 TB from a consumer cloud backup over a 100 Mbps connection takes roughly 27 days. Restoring the same 30 TB from a server in the same data center over a 10 Gbps internal link takes hours.

None of this is theoretical. The 2026 conversations on r/sysadmin and r/homelab are full of people who hit a wall with cloud-only backup at the 30–100 TB range and started shopping for dedicated offsite hardware. The pattern is consistent: cloud is great for the first copy, but the second offsite copy wants to live on something you actually own the schedule for.

## Why the 3-2-1 Rule Still Runs the Show

If you spend five minutes reading backup literature, you will run into the 3-2-1 rule. Coined back when tape drives were a thing and refined by vendors like Veeam and Acronis into the modern 3-2-1-1 variant, it is short enough to fit on a sticky note:

- **3** copies of your data — the production copy plus two backups.
- **2** different media types — disk and tape, disk and cloud, SSD and HDD, whatever separates failure domains.
- **1** copy stored offsite — this is the part an offsite backup server solves.
- (The newer **3-2-1-1** adds one air-gapped or immutable copy so ransomware cannot encrypt the backups along with the originals.)

An offsite backup server is the explicit answer to that third bullet. It is the "1" in 3-2-1. Without it, you have a local backup strategy, not a disaster recovery strategy. The two are not the same thing, and conflating them is how companies discover, mid-incident, that their "backup" was on the same SAN as the production volume that just died.

> A balanced 3-2-1 strategy often combines both: fast local recovery from on-premises backups, and robust disaster recovery from offsite/cloud copies. — HYCU

The offsite leg is also where most of the cost lives, which is why picking the right hosting model matters more than picking the right backup software. Software is replaceable; a four-figure monthly bandwidth bill is not.

## Three Ways to Build an Offsite Backup Server

There are basically three deployment styles, and they are not mutually exclusive.

### Option 1: Cloud Object Storage (S3, B2, R2)

You ship data to an S3-compatible API and pay per GB stored plus per GB egress. Cheap to start, painful to restore from at scale, and you are at the mercy of the provider's pricing changes. Reddit's r/selfhosted crowd routinely lands on Backblaze B2 as "the cheapest I could find in Europe" for a hobbyist offsite target, but the same people note that egress and API call costs climb fast once you start doing real restores.

### Option 2: A Rented Offsite Dedicated Server

You rent a bare-metal box in a remote data center, install your backup software of choice (Borg, Restic, UrBackup, Veeam, rsync, rsnapshot — pick your religion), and treat it like your own remote appliance. Bandwidth is usually unmetered or capped at a generous port speed, storage is whatever disks you provisioned, and you control the encryption keys end to end. This is the model that scales cleanly past 10 TB without per-GB anxiety.

### Option 3: A Storage Node Attached to an Existing Server

This is the middle ground that has gotten popular recently. You already have a primary server somewhere, and you attach a chunk of raw storage in the same data center over a fast internal link — FTP, SFTP, or Samba — for near-zero latency and zero internal traffic cost. It is not "offsite" relative to that primary server, but it is offsite relative to *your office or your on-prem rack*, which is usually what people actually mean.

GTHost's Storage Nodes are a clean example of this third pattern, and pairing a Storage Node with a dedicated server in a *different* data center gives you a genuine 3-2-1 topology with two geographic locations. More on that below.

## What to Look For in an Offsite Backup Hosting Provider

Before we get into specific plans, here is the shortlist of criteria that actually matter when you are shopping for offsite backup hardware. Most of them are not on the marketing pages.

1. **Bandwidth model.** Unmetered ports beat metered egress every time for backup workloads, because backups are write-heavy and restores are read-heavy, and you do not want to hesitate before pulling a 5 TB restore because of the bill.
2. **Geographic separation.** An offsite copy in the same city as your primary is better than nothing, but a different metro region (or a different continent, depending on your threat model) is the actual goal.
3. **Internal traffic pricing.** If your primary server and your backup target are in the same data center, the traffic between them should be free. If it is not, find another provider.
4. **Storage tier options.** SSD is fast but expensive per terabyte. SAS/NVMe enterprise disks and high-capacity HDD tiers are what make 10 TB+ backups affordable.
5. **Deployment speed.** When you need a second offsite location *today* because something just went wrong, "submit a ticket and we will get back to you in 48 hours" is not an acceptable answer. Five-to-fifteen-minute automated deployment is.
6. **No setup fees and month-to-month billing.** Backups are a long-term commitment, but you should not be locked into a long-term contract on day one. The ability to walk away after a month is a feature, not a bug.
7. **Encryption and isolation.** AES-256 at rest and TLS 1.2+ in transit are the baseline. Ideally you hold the keys.
8. **IPMI / out-of-band access.** If you are running a real dedicated server, you want IPMI so you can rescue a broken boot configuration without a support ticket.
9. **Transparent pricing.** If a provider cannot show you the full bill before checkout, that is a red flag.

GTHost ticks most of these boxes — 22 locations across North America, Europe, and the Middle East; unmetered bandwidth from 300 Mbps up to 10 Gbps; free internal traffic between servers and Storage Nodes in the same data center; no setup fees; month-to-month billing; IPMI included on dedicated servers; and a public Looking Glass for network diagnostics. You can 👉 [verify the current feature list and deploy a node here](https://bit.ly/GthOst).

## GTHost as an Offsite Backup Platform: Storage Nodes and Dedicated Servers

GTHost is a Canadian hosting provider operating out of 22 partner data centers. Its catalog is built around three product lines that map cleanly onto offsite backup use cases:

- **Storage Nodes** — raw, mountable storage attached to a server in the same data center, billed flat per terabyte with free internal traffic.
- **1 Gbps Instant Dedicated Servers** — bare-metal Supermicro blades with Intel Xeon or AMD EPYC CPUs, billed monthly, deployed in 5–15 minutes.
- **10 Gbps Dedicated Servers** — same hardware family, fatter pipes, for backup workloads that need to absorb or restore large volumes quickly.
- **VPS** — virtual machines starting at $4/mo, useful as a lightweight offsite target for small datasets or as a control plane that orchestrates backups to a Storage Node.

For a textbook offsite backup deployment, the pattern that makes the most sense is: rent a dedicated server in one data center as your primary workload host, attach a Storage Node in the same facility for fast local snapshots, and either rent a second dedicated server or a second Storage Node in a *different* GTHost location as the geographically separated offsite leg of your 3-2-1 strategy. Internal traffic in each data center is free, and you only pay for internet egress when you replicate between locations or pull a restore back to your office.

## Full Plan Comparison: GTHost Storage Nodes

These are the four Storage Node tiers currently listed on the official pricing page. All plans include same-datacenter deployment, free internal traffic to your GTHost servers, instant setup, no contracts, and no setup fee. Each plan can be deployed with optional paid internet access for external reach.

| Plan | Storage Capacity | Price (Monthly) | Internal Traffic | Best For | Get This Plan |
|------|------------------|-----------------|------------------|----------|---------------|
| SNB-1 | 1 TB | $10.00 | Free (same datacenter) | Personal projects, small website backups, config snapshots |  [Deploy SNB-1](https://bit.ly/GthOst) |
| SNB-3 | 3 TB | $25.00 | Free (same datacenter) | Small business file backups, single-server offsite leg |  [Deploy SNB-3](https://bit.ly/GthOst) |
| SNB-5 | 5 TB | $40.00 | Free (same datacenter) | Mid-size database dumps, multi-site log retention |  [Deploy SNB-5](https://bit.ly/GthOst) |
| SNB-10 | 10 TB | $75.00 | Free (same datacenter) | Full server images, large media archives, dev/CI artifact storage |  [Deploy SNB-10](https://bit.ly/GthOst) |

### Optional Internet Access Tiers (For External Reach)

Internal traffic between your GTHost servers and a Storage Node is always free. If you need to reach the Storage Node from outside the data center — say, from your office, an on-prem NAS, or a non-GTHost cloud instance — you add one of the following internet bandwidth buckets:

| External Bandwidth | Price (Monthly) | Notes |
|--------------------|-----------------|-------|
| 10 TB | $4.99 | Add anytime, no contract |
| 20 TB | $8.99 | Add anytime, no contract |
| 30 TB | $12.99 | Add anytime, no contract |
| 50 TB | $19.99 | Add anytime, no contract |
| 100 TB | $34.99 | Add anytime, no contract |

The math here is friendly. A 10 TB Storage Node with 100 TB of external bandwidth costs $75 + $34.99 = $109.99 per month, flat. Compare that to restoring 10 TB from a typical consumer cloud service at per-GB egress rates and the picture clarifies quickly.

## Full Plan Comparison: 1 Gbps Instant Dedicated Servers

For backup workloads that need compute alongside storage — running Borg server-side, deduplicating with Restic, hosting a UrBackup or Bareos controller, or running ZFS with snapshots — a dedicated server is the better fit. These are the headline configurations shown on the GTHost homepage and 1 Gbps Instant Servers page. All include IPMI, free setup, 5–15 minute delivery, unmetered bandwidth, and Linux auto-deploy (CentOS, Ubuntu, Debian, Fedora).

| Plan | CPU | RAM | Storage | Bandwidth | Price (Monthly) | Trial Price | Get This Plan |
|------|-----|-----|---------|-----------|-----------------|-------------|---------------|
| Entry | Xeon E3-1265Lv3 (4c/8t, 2.5–3.2 GHz) | 32 GB DDR3 1666 MHz | 960 GB SSD | 300 Mbit/s unmetered | $59 | $5/day |  [Deploy Entry Server](https://bit.ly/GthOst) |
| Mid | Xeon Silver 4116 (12c/24t, 2.1–3.0 GHz) | 96 GB DDR4 2400 MHz | 2 × 960 GB SSD | 300 Mbit/s unmetered | $89 | $7/day |  [Deploy Mid Server](https://bit.ly/GthOst) |
| High | Xeon Gold 6152 (22c/44t, 2.1–3.7 GHz) | 192 GB DDR4 2666 MHz | 2 × 1.92 TB SSD | 300 Mbit/s unmetered | $129 | $7/day |  [Deploy High Server](https://bit.ly/GthOst) |

### Detroit High-Density Specials

GTHost advertises its Detroit data center as its lowest-priced location, with discounted configurations that often undercut the standard 1 Gbps lineup. These are the same Supermicro blades, just priced aggressively because of the high-density facility.

| Configuration | CPU | RAM | Storage | Bandwidth | Price (Monthly) | Get This Plan |
|---------------|-----|-----|---------|-----------|-----------------|---------------|
| Detroit 1 | 1 × Silver 4116 (12c/24t) | 96 GB | 2 × 960 GB SSD | 300 M | $79 |  [Deploy Detroit 1](https://bit.ly/GthOst) |
| Detroit 2 | 1 × Gold 6152 (22c/44t) | 192 GB | 2 × 1.92 TB SSD | 300 M | $99 |  [Deploy Detroit 2](https://bit.ly/GthOst) |
| Detroit 3 | 1 × Gold 6238R (28c/56t) | 192 GB | 2 × 1.92 TB SSD | 300 M | $159 |  [Deploy Detroit 3](https://bit.ly/GthOst) |
| Detroit 4 | 1 × EPYC 7452 (32c/64t) | 256 GB | 2 × 1.92 TB SSD | 300 M | $189 |  [Deploy Detroit 4](https://bit.ly/GthOst) |
| Detroit 5 | 1 × EPYC 7452 (32c/64t) | 256 GB | 2 × 1.92 TB SSD | 2 G | $289 |  [Deploy Detroit 5](https://bit.ly/GthOst) |
| Detroit 6 | 2 × EPYC 7452 (64c/128t) | 512 GB | 2 × 1.92 TB SSD | 300 M | $299 |  [Deploy Detroit 6](https://bit.ly/GthOst) |
| Detroit 7 | 1 × EPYC 7662 (64c/128t) | 512 GB | 2 × 480 GB + 2 × 3.84 TB | 2 G | $359 |  [Deploy Detroit 7](https://bit.ly/GthOst) |
| Detroit 8 | 2 × EPYC 7702 (128c/256t) | 512 GB | 2 × 480 GB + 2 × 3.84 TB | 2 G | $549 |  [Deploy Detroit 8](https://bit.ly/GthOst) |

The Detroit 7 and Detroit 8 configurations are particularly interesting for backup workloads because of the 2 × 3.84 TB secondary storage tier — you can use the smaller NVMe pair for the working set and the larger SSD pair for retention, all on the same box.

## Current Promotions and Trial Offers

GTHost runs a rolling set of promotions that are worth knowing about before you commit:

- **Low-cost trial period.** Starting at $5/day for 1 Gbps servers (and from $6/day for higher-tier configurations), you can run a server for 1 to 10 days before deciding to convert to a monthly plan. This is genuinely useful for validating that a backup workflow performs the way you expect before you sign up for a month.
- **30% off the first month** on any Instant Dedicated Server (commonly listed on coupon aggregators; check the live promotions page for the current code).
- **40% off the first quarter** on Storage Dedicated Servers, advertised on third-party coupon listings.
- **25% off dedicated server hosting** as a general discount surfaced by multiple coupon sites.
- **AMD EPYC sale.** Heavily discounted EPYC configurations across multiple locations, including the Detroit specials above and additional SKUs in Atlanta, Phoenix, Chicago, Los Angeles, Madrid, Toronto, and Santa Clara.
- **AMD Ryzen 9950X servers now live** in Madrid, Toronto, Los Angeles, and Santa Clara — relevant if you want a recent single-thread powerhouse as the orchestration node for a backup pipeline.
- **No setup fees** across the entire catalog, and month-to-month billing with no lock-in contracts.

The honest summary: GTHost is not the kind of provider that runs a single hero coupon. It runs a permanent low-price-trial structure plus rotating location-specific markdowns. The safest move is to 👉 [check the live promotions page through this link](https://bit.ly/GthOst) before deploying, because the markdowns move around between data centers.

## How to Actually Set Up an Offsite Backup Server with GTHost

Here is a pragmatic, no-vendor-lock-in recipe that works for anything from a homelab to a small business.

1. **Pick a primary location.** Choose the GTHost data center closest to your users or your on-prem infrastructure. Low latency matters more for the primary than for the backup.
2. **Deploy a dedicated server.** Use one of the 1 Gbps configurations (or a Detroit special if you want the aggressive pricing). Install your preferred Linux distribution via the auto-deploy tool — Ubuntu and Debian are the safe defaults.
3. **Attach a Storage Node in the same data center.** Pick SNB-5 or SNB-10 depending on your dataset size. Mount it via SFTP or Samba. This becomes your *local* backup tier — fast, free internal traffic, low RPO.
4. **Deploy a second Storage Node or a second small dedicated server in a different GTHost city.** Los Angeles plus New York, or Toronto plus Madrid, or any pair that puts a few hundred kilometers and a separate power grid between your two copies. This is your offsite leg.
5. **Choose your backup tool.** BorgBackup and Restic are the modern deduplicating choices; rsnapshot is the simple classic; UrBackup and Bareos are the full-featured enterprise-ish options; Veeam is the Windows-shop default. All of them run fine on a GTHost dedicated server.
6. **Encrypt before you ship.** Both Borg and Restic encrypt client-side by default. Hold your own keys. Do not store the keys on the same machine the backups came from.
7. **Schedule and monitor.** Cron plus a simple health-check script that alerts you when a backup window is missed is enough for most small setups. UrBackup and Bareos have built-in reporting.
8. **Test a restore.** This is the step everyone skips and everyone regrets skipping. Pull a real file, a real database dump, or a real VM image back from the offsite leg at least once a quarter.

The whole stack — primary server, same-datacenter Storage Node, offsite Storage Node in a second city — can be running inside an hour thanks to the 5–15-minute automated deployment. You can 👉 [start that deployment here](https://bit.ly/GthOst).

## Security Considerations for Offsite Backup Servers

A backup server is a high-value target. Ransomware crews specifically hunt for backup infrastructure because wiping it is how they create leverage. The defensive baseline, drawn from current guidance across Zmanda, Object First, ExaGrid, and Rubrik, looks like this:

- **Encryption at rest.** AES-256 on the storage target. Both Borg and Restic handle this natively.
- **Encryption in transit.** TLS 1.2 or higher, or SSH-based transport (SFTP, rsync over SSH). GTHost's Storage Nodes support SFTP out of the box.
- **Immutable or append-only targets.** Either use a filesystem that supports immutable snapshots (ZFS, Btrfs) or write backups to a target where the backup process has append-only permissions.
- **Air gap where possible.** The 3-2-1-1 variant adds an air-gapped or offline copy. A Storage Node that you only mount during the backup window and unmount afterward is a poor-man's air gap, and it works.
- **Separate credentials.** The backup server should not share SSH keys, API tokens, or admin accounts with the production infrastructure. If production gets popped, the backup credentials should still be clean.
- **Network isolation.** Use the private-network feature on the dedicated server to keep the backup traffic off the public interface entirely. GTHost supports private networking on its bare-metal servers, which is exactly the configuration you want here.

## Real-World Use Cases

A few patterns that show up repeatedly in the wild:

- **The 100 TB fileserver problem.** A Windows file server with ~30 TB of active data and ~100 TB total. Local backup to a NAS, offsite backup to a GTHost dedicated server in a different metro, with Borg deduplication cutting the actual transfer volume significantly. Restores tested quarterly.
- **The multi-site SMB.** Three offices, each with a local NAS, all replicating nightly to a single GTHost Storage Node in a central data center, with a second Storage Node in a different city as the offsite leg. Total cost is in the low hundreds per month, flat.
- **The dev/CI artifact archive.** Build artifacts and release packages pushed from a CI pipeline to a GTHost Storage Node over SFTP, with an external bandwidth bucket sized to the team's pull patterns. Free internal traffic between the build server and the storage keeps the recurring cost predictable.
- **The homelab offsite.** A single enthusiast running Proxmox at home, pushing ZFS snapshots to a small GTHost VPS or Storage Node in another country. Cheap, simple, and survives a house fire.

## What Users Actually Say

Independent reviews of GTHost are consistently positive on the things that matter for a backup workload. Trustpilot shows a 4.5-out-of-5 score across 53 reviews, with the bulk of ratings in the 5-star bucket. Common themes from Trustpilot, HostAdvice, LowEndBox, and HostSearch reviews:

- Hardware quality and storage speeds are described as solid and consistent.
- Setup genuinely lands inside the advertised 5–15-minute window for the auto-deploy Linux configurations.
- Support is responsive and polite, with the in-house maintenance model cited as a reason pricing stays competitive.
- The 99.9% uptime guarantee is reported as being met in practice.
- The trial period is called out repeatedly as a low-risk way to validate a workload before committing.

The complaints that show up are the usual ones for any budget-friendly bare-metal provider: occasional stock shortages on specific configurations in popular locations, and a la carte pricing for things like additional IPs or external bandwidth that can surprise people who do not read the pricing page carefully. Neither is a dealbreaker for a backup workload, but both are worth knowing going in.

## Pricing Reality Check

Let us put some concrete numbers on the table for a realistic small-business offsite backup deployment using GTHost:

- **Light scenario — 3 TB offsite, no compute needed.** SNB-3 Storage Node ($25/mo) + 20 TB external bandwidth ($8.99/mo) = **$33.99/mo flat**. Enough to receive 3 TB of nightly incremental backups from an office NAS and serve occasional restores.
- **Medium scenario — 10 TB offsite with a controller.** Detroit 2 server (1 × Gold 6152, 192 GB, 2 × 1.92 TB SSD, $99/mo) + SNB-10 Storage Node in a second city ($75/mo) + 30 TB external bandwidth ($12.99/mo) = **$186.99/mo** for a two-location 3-2-1 setup with a real controller node.
- **Heavy scenario — 30+ TB with fast restores.** Detroit 7 (1 × EPYC 7662, 512 GB, 2 × 480 GB + 2 × 3.84 TB, 2 G port, $359/mo) as the primary backup controller, plus a second Storage Node in another city, plus the 100 TB external bandwidth bucket. You are still under $500/mo for a setup that would cost several times that on a per-GB cloud object store once you factor in restore egress.

These are not promotional prices. They are the everyday listed rates before any of the current coupons are applied. With a 30% off first-month or 40% off first-quarter code stacked on top, the entry cost drops further for the initial validation period.

## Frequently Asked Questions

**Is an offsite backup server better than cloud backup?**
It depends on volume. Below a couple of terabytes, cloud object storage is simpler and cheaper. Above that, the per-GB egress economics flip and a rented dedicated server or storage node with flat-rate bandwidth wins, especially for restores.

**Do I need a dedicated server, or is a Storage Node enough?**
If you just want a place to push encrypted backup archives from a server you already control, a Storage Node is enough. If you want to run a backup controller, deduplication engine, or snapshot manager on the remote side, you want a dedicated server (or a VPS for smaller setups).

**How does GTHost's affiliate-tracked signup work?**
The signup link carries the affiliate identifier in the URL path. Clicking through, registering, and then deploying any plan attributes correctly. You can 👉 [use this link to sign up and deploy](https://bit.ly/GthOst).

**Can I try before I commit?**
Yes. GTHost offers a 1–10 day trial starting at $5/day for 1 Gbps servers and $6/day for higher-tier configurations, with no obligation to convert to a monthly plan.

**What locations are available?**
22 data centers across the US, Canada, Europe, and the Middle East, including Los Angeles, New York, Dallas, Seattle, Chicago, Detroit, Atlanta, Phoenix, Santa Clara, Toronto, Madrid, and others. The full current list is on the deployment page.

**Does GTHost support Windows on dedicated servers?**
Yes, Windows is available as an OS option on dedicated servers, alongside CentOS, Ubuntu, Debian, and Fedora for auto-deploy Linux. Confirm current Windows licensing pricing on the plan page at checkout.

**Is bandwidth really unmetered?**
On the dedicated server plans, yes — the listed port speed (300 Mbps, 1 Gbps, 2 Gbps, 10 Gbps) is unmetered. Storage Nodes have free internal traffic and optional paid external bandwidth buckets for access from outside the data center.

## The Bottom Line

An offsite backup server is the difference between a backup strategy and a disaster recovery strategy. The 3-2-1 rule has not been refined away by the cloud — if anything, ransomware has made the offsite leg more important than ever. The question is not whether you need one, but how you want to pay for it: per gigabyte on a metered cloud object store, or flat-rate on hardware you control.

For datasets above a few terabytes, the flat-rate side of that equation wins, and GTHost's combination of Storage Nodes, instant dedicated servers, 22 locations, unmetered bandwidth, free internal traffic, no setup fees, and a $5/day trial period makes it a clean fit for the offsite leg of a 3-2-1 setup. The trial pricing means you can validate the whole pipeline — primary server, same-DC storage, offsite storage in a second city — for the cost of a couple of coffees before you commit to a monthly plan.

If you are ready to build it, 👉 [start here and deploy your first offsite backup server today](https://bit.ly/GthOst).
