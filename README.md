## WHMCS DNS Provisioning Outage & Latency Optimization

### 1. The Root Cause: Why was the system timing out?

**The Outage(Inode Exhaustion):** Initially, the WHMCS UI was completely hanging and returning timeouts when users tried to manage DNS zones. The root cause was not network failure, but a storage exhaustion issue on our Central DNS hub.

A remote node in our cluster had previously gone offline. Because the Central Hub could not reach it, it started generating "retry" files in a queue (`/var/cpanel/dnsrequests_db`). Over time, this queue accumulated over **1.3 million orphaned files**. While it didn't fill up the hard drive's storage space, it consumed 100% of the server's **inodes**.

With zero inodes available, the server was effectively paralyzed. It couldn't write new temporary files, process WHMCS API requets, or even renew it's own cPanel license.

**The Fix:** I wiped the 1.3 million orphaned files, removed the dead nodes from the configuration, forced a license renewal, and restarted the `dnsadmin` service. System stability was immediately restored.

### 2. The Bottleneck: Why Was Provisioning so slow?

The image below is an example of logs generated whe a DNS zone is created.
![Initial logs](./logs.png)

The timestamps:

- **When was the zone created?** at `2026-06-24 06:55:44`
- **When was the final record added?** at `2026-06-24 06:56:02`
- **What was the total time taken?** `~ 18 seconds`

### Why was such amount of time taken to create only one zone with it's records?

#### 1. The The ModulesGarden DNS Manager Limitation.

The ModulesGarden DNS Manager is designed to be a "universal" plugin. It doesn't just connect to cPanel; it connects to Cloudflare, AWS Route 53, PowerDNS, etc.

Because every single one of those third-party APIs handles "bulk" uploads differently (and some don't support bulk uploads at all), ModulesGarden took the lazy, universally compatible route in their PHP code.

When I assign a template with 10 records, the plugin runs a standard PHP `foreach` loop:

```php
foreach ($records as $record) {
    send_api_call($record);
    wait_for_response();
}
```

#### 2. The cPanel Cluster Sync

For every single one of the above API calls, cPanel is not just writing a file to the local hard drive. It is saving the record, opening the `clusterqueue`, communicating securely with `ns1`, `ns2` and `ns3`, verifying the sync, and then reporting success back to WHMCS.

If each API round-trip and cluster broadcast takes roughly 2 seconds, multiplying that by 9 sequentail steps (as seen in the above image) equals 18 seconds.

### 3. The Solution: "The Template Bypass"

To solve this, I realized I needed to stop WHMCS from micromanaging the cPanel server. cPanel is perfectly capable of building a zone instantly on its own.

1. **Empowering the Server:** I took our standard Cloudoon DNS blueprint(SOA, Nameservers) and hardcoded it directly into cPanel's native `/var/cpanel/zonetemplates/standard` file on the Central Hub.

2. **Silencing WHMCS:** I went into WHMCS and deleted all default records from the DNS Manager templates, and disabled the core WHMCS server settins that forcefully inject nameservers.

**The Result:** when a client orders a domain, WHMCS now fires exactly **one** API command("Create Zone"). It immediately disconnects. cPanel receives the command, grabs the local template, and builds the entire foundational zone instantly.

The deployment time dropped from **18 seconds** to roughly **2 seconds**
![final](./final.png)

### 4. Discovered Limitations with the above solution.

During this optmization, I discovered a hardcoded bug and limitation within the ModuleGarden plugin itself that I think you should be aware of:

#### 1. The "Synchronization Cron" Limitation(Inconsistency Deletions)

ModulesGarden includes a "Synchronization Cron" intended to automatically clean up and delete local cPanel zones if a client moves their global nameservers elsewhere(e.g., to Cloudflare)

- **The Conflict:** To achieve our 1-second latency fix, I intentionally cleared the default nameservers out of the WHMCS Server Configuration. If the Synchronization Cron runs, it will compare the live cPanel zone (which has `ns1.cloudoon.com`) against the WHMCS Server Configuration (which is now intentionally blank). It will register this as an **"inconsistency"** and aggressively **delete every single zone on the server.**

- **The Workaround:** The ModulesGarden Synchronization Cron should neither be enabled nor run. This architecture now relies entirely on cPanel's native cluster daemon to handle backend synchronization flawlessly, rendering the WHMCS cron completely unnecessary and highly dangerous to our optimized setup.
