# Ubuntu VPS server: is $1.99 enough, how much RAM do you actually need, and which LTS should you pick? (BageVM plan comparison table)

BageVM's cheapest Ubuntu-capable box is listed at **$1.99 a month in Los Angeles**: 1 vCPU, 1GB RAM, 10GB SSD, 1TB of transfer. Compare that with $5.00 for a 1GB plan at ColossusCloud or $5.90 at DropVPS and the price gap is the first thing that jumps out. The catch sits in the same row: 10GB of disk.

Below is the full plan table as BageVM's pricing page shows it, a workload-by-workload answer to "is 1GB enough", the LTS decision, what to do in the first ten minutes after deploy, and the three things the pricing page does not state that you should confirm before paying.

> **Quick pick:** most readers running WordPress, a small API, or two or three Docker containers should take the **Los Angeles STARTER at $3.99/mo** (2 vCPU, 2GB RAM, 20GB SSD, 2TB transfer). A static site, reverse proxy, WireGuard endpoint, or throwaway test box runs fine on the **$1.99 TINY**. If your users are in Asia, the Hong Kong equivalents cost $1 to $5 more per month for identical specs.
> 👉 [Check BageVM's current plan prices and stock](https://www.bagevm.com/aff.php?aff=71)

## BageVM's Ubuntu plans, as listed today

BageVM's pricing page groups plans by location rather than by workload series. Both locations carry the same four plan names with different prices.

**Los Angeles**

| Plan | vCPU / RAM | SSD | Transfer | Price | Order |
| --- | --- | --- | --- | --- | --- |
| TINY | 1 vCPU / 1GB | 10GB | 1TB | $1.99 | [Order Los Angeles TINY](https://www.bagevm.com/aff.php?aff=71) |
| STARTER | 2 vCPU / 2GB | 20GB | 2TB | $3.99 | [Order Los Angeles STARTER](https://www.bagevm.com/aff.php?aff=71) |
| MEDIUM | 2 vCPU / 4GB | 30GB | 5TB | $5.99 | [Order Los Angeles MEDIUM](https://www.bagevm.com/aff.php?aff=71) |
| LARGE | 4 vCPU / 8GB | 50GB | 10TB | $10.99 | [Order Los Angeles LARGE](https://www.bagevm.com/aff.php?aff=71) |

**Hong Kong**

| Plan | vCPU / RAM | SSD | Transfer | Price | Order |
| --- | --- | --- | --- | --- | --- |
| TINY | 1 vCPU / 1GB | 10GB | 1TB | $2.99 | [Order Hong Kong TINY](https://www.bagevm.com/aff.php?aff=71) |
| STARTER | 2 vCPU / 2GB | 20GB | 2TB | $5.99 | [Order Hong Kong STARTER](https://www.bagevm.com/aff.php?aff=71) |
| MEDIUM | 2 vCPU / 4GB | 30GB | 5TB | $8.99 | [Order Hong Kong MEDIUM](https://www.bagevm.com/aff.php?aff=71) |
| LARGE | 4 vCPU / 8GB | 50GB | 10TB | $15.99 | [Order Hong Kong LARGE](https://www.bagevm.com/aff.php?aff=71) |

Two things the page itself says, and one it doesn't. It carries a disclaimer that "the products and prices in the table may not be updated in time due to adjustment, for reference only", so treat the figures as list prices to re-check at checkout. It gives vCPU counts without naming the processor model. And it displays prices as flat figures without spelling out the billing period, so confirm whether you're being quoted monthly or annually before you pay.

The Hong Kong premium scales with the plan: $1 a month more on TINY, $2 on STARTER, $3 on MEDIUM, $5 on LARGE. You're paying purely for location. If your audience is in Europe or the Americas, that money buys you nothing but latency in the wrong direction.

## Price per gigabyte of disk is where the cheap plan stops being cheap

Every BageVM plan is generous on bandwidth and thin on storage. The $1.99 TINY includes 1TB of transfer; the $10.99 LARGE includes 10TB. A 1GB plan at ColossusCloud costs $5.00 and ships with 100GB of disk and 2TB of transfer. DropVPS charges $5.90 for 30GB of NVMe and 1TB.

So the honest framing: BageVM wins the entry price by a wide margin and wins on transfer at every tier, but you get roughly a tenth of the disk per dollar at the bottom of the range. To reach 50GB of SSD at BageVM you're at $10.99, which is more than double ColossusCloud's 4GB plan at $20 for 150GB... no, put that comparison aside, the relevant one is simpler. If storage is your constraint, BageVM is the wrong shortlist entry, regardless of the $1.99 headline.

What actually fills a 10GB disk on a fresh Ubuntu server: Docker images, package caches, application logs, and database dumps. A base Ubuntu Server install plus a couple of Docker images can consume several gigabytes before you've stored a single user file. That's the reason the $1.99 plan suits stateless workloads and not much else.

👉 [See which BageVM plans are in stock right now](https://www.bagevm.com/aff.php?aff=71)

## Is 1GB enough? Rules by workload

Minimum specs only cover the operating system. A real deployment also needs headroom for the web server, the database, logs, backups, security tooling, traffic spikes, and package updates. With that in mind, here's how the four plans map onto common workloads.

**1GB (TINY, $1.99).** Static HTML behind Nginx, a Caddy reverse proxy, a WireGuard or OpenVPN endpoint, a monitoring agent, a Telegram or Discord bot, a cron-driven scraper, or a staging box you rebuild often. No database, or SQLite at most.

**2GB (STARTER, $3.99).** WordPress or any LAMP/LEMP stack. MySQL and PHP alongside Nginx on 1GB leaves almost nothing for the OS, and the database is the first process to suffer under a traffic bump. 2GB is also the sensible floor for a single Node.js or Django app with a build step.

**4GB (MEDIUM, $5.99).** Docker with three or more containers, a Postgres instance with real data, a Next.js front end plus an API, or a small self-hosted stack (Nextcloud, Gitea, Uptime Kuma, Vaultwarden on one box). Plan for each container, each background process, and the log growth that comes with them rather than for the container count alone.

**8GB / 4 vCPU (LARGE, $10.99).** Several databases on one host, CI runners, a Minecraft server for a small group, or a box where you'd rather over-provision than debug out-of-memory kills at midnight. Game servers need the CPU and player count checked specifically, not just the RAM number.

If you're between two tiers, the cheaper upgrade path is to start one tier lower and rebuild on a bigger plan when you hit swap. The $2 difference between TINY and STARTER is small enough that guessing wrong costs less than a day of tuning a 1GB box to survive MySQL.

## Ubuntu versions: pick an LTS, and don't upgrade in place

Ubuntu ships two kinds of release. Interim versions get nine months of support, LTS versions get five years of security updates. For a server you're going to leave running, the choice is LTS, always. Ubuntu 24.04 LTS is supported through 2029, and newer LTS images (26.04) now appear in some clouds' template lists.

What BageVM actually offers as an OS template isn't stated on the pricing page I checked, so confirm the version during the order flow rather than assuming 24.04 or 26.04. If both are available, 24.04 has the deeper pool of third-party tutorials and control-panel support; 26.04 buys a longer runway before the next migration.

On moving between LTS releases later, the safer route is a fresh install plus a data migration rather than an in-place `do-release-upgrade`. Clean installs tend to be more stable, and running old and new servers side by side during the cutover removes the downtime risk. On BageVM that overlap costs $1.99 for a month, which is about as cheap as insurance gets.

## The first ten minutes after deploy

Ubuntu's defaults are reasonable, but the OS doesn't secure the environment by itself. Your server still needs access controls, firewall rules, updates, monitoring, and backups. In order:

bash
# 1. Patch before anything else
sudo apt update && sudo apt upgrade -y

# 2. Create a non-root user and give it sudo
adduser deploy
usermod -aG sudo deploy

# 3. Copy your SSH key over, then disable password login
# (in /etc/ssh/sshd_config: PasswordAuthentication no)

# 4. Firewall: allow SSH, then everything you actually serve
sudo ufw allow OpenSSH
sudo ufw allow 80,443/tcp
sudo ufw enable

# 5. Services you install should survive a reboot
sudo systemctl enable --now nginx


Then two habits. Disable services you're not using, since every listening port is surface area. And set up off-server backups, because a snapshot on the same provider isn't a backup strategy. Nothing on BageVM's pricing page mentions automated backups or snapshots, so assume you're building that yourself with `restic`, `borg`, or object storage elsewhere.

## Self-managed means you own the pager

BageVM's pricing page doesn't describe a managed tier, so treat these as unmanaged servers: you handle installation, updates, security, monitoring, backups, and troubleshooting. That division of labour is a large part of why the prices look the way they do.

Self-managed suits developers, sysadmins, and small teams who are comfortable on the command line and want root access without a support ticket in the way. If you'd rather not think about kernel updates or a failed `apt` upgrade on a Saturday, buy managed hosting at two to four times the price and skip this entire category. There's no shame in it, and no amount of $1.99 makes up for a server you can't fix.

## One limitation worth asking about before you order

A user on LowEndTalk reported in October 2024 that outbound connections on port 22 were blocked on their BageVM server, that support declined to unblock it, and that the service was terminated and refunded, minus roughly $0.91 in transaction fees they say wasn't returned. That's a single report from two years ago, and provider policies change. It still matters for one specific reason: if your workflow depends on `git push` over SSH, `rsync` to another host on port 22, or deploying to a remote server over SSH from this box, ask support whether outbound port 22 is open before you pay. If it isn't, change the SSH port on the destination or use HTTPS remotes.

The same thread also tells you something useful about refunds: one was issued, and a fee was deducted. BageVM's pricing page states no refund window or trial period, so get the terms in writing from support if the $1.99 isn't a sum you're willing to write off.

## How BageVM compares on the entry tier

Prices below are the cheapest 1GB-class plans I could verify at each provider, with the page dates noted where they differ.

| Provider | Cheapest 1GB plan | Disk | Transfer | Notes |
| --- | --- | --- | --- | --- |
| BageVM | $1.99/mo (Los Angeles) | 10GB SSD | 1TB | Hong Kong version $2.99 |
| ColossusCloud | $5.00/mo | 100GB | 2TB | 14-day refund, daily backups, 6 locations |
| DropVPS | $5.90/mo | 30GB NVMe | 1TB | 99.99% uptime SLA, 50+ locations |
| Liquid Web | $17/mo | not stated | not stated | Page dated December 2024, configurations not published |

Read that table as a shape rather than a ranking. BageVM is the cheapest entry point by a factor of two and a half, and it's the only one of the four where the 1TB transfer allowance doesn't come with a $5 floor. It's also the only one where you're giving up an order of magnitude of disk at that price. ColossusCloud is the pick if you need storage or want a documented refund window. Liquid Web's figure comes from an old promotional page with no configuration detail, so treat $17 as a stale reference point rather than a current market price.

## Which plan to actually buy

Match the workload, not the spec sheet.

Static site, proxy, VPN endpoint, bot, or a box you'll rebuild next month → Los Angeles TINY at $1.99. Extra RAM won't make a static page faster.

WordPress, a single app server, or a couple of containers → Los Angeles STARTER at $3.99. The jump from 1GB to 2GB is the one upgrade that reliably prevents problems.

Multiple containers with a real database, or a self-hosted tool stack → Los Angeles MEDIUM at $5.99.

Users concentrated in East or Southeast Asia, and the latency is worth $1 to $5 a month → the Hong Kong equivalent.

Need 100GB of disk, managed support, or a published refund policy → none of these plans, and the $1.99 headline isn't relevant to your decision.

Before you pay, confirm three things the pricing page leaves open: the billing period and the renewal price, the Ubuntu version in the template list, and the refund terms. Those three answers decide whether a $1.99 server is a bargain or a detour.

👉 [Start with BageVM's current pricing and pick a location](https://www.bagevm.com/aff.php?aff=71)
