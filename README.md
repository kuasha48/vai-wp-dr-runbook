# 🚨 VAI WordPress Disaster Recovery (DR) Runbook

## 📞 Emergency Contact Information
*   **Primary System Admin:** [Name] - [Phone Number]
*   **Additional Contact:** [Name] - [Phone Number] [Designation]
*   **Client Point of Contact:** [Client Name] - [Client Phone Number]
*   **Hosting Provider:** DigitalOcean Support (Critical Escalation via Dashboard)

## 🔐 Infrastructure Access Directory
*   **Server Credentials Vault:** Stored securely in [e.g., Bitwarden / 1Password]
*   **DigitalOcean Account:** Registered under client corporate email.
*   **Cloudflare Account:** Linked to proxy infrastructure.

---

## 🏃‍♂️ Scenario A: Single Droplet Recovery (Cold Standby)
*Use this section if running the single-droplet architecture.*

### Phase 1: Detection
1. Confirm server failure via uptime monitoring alerts.
2. Attempt to ping the main domain to verify the drop.

### Phase 2: Compute Restoration
1. Log into the **DigitalOcean Dashboard**.
2. Navigate to **Droplets** -> Select the failed WordPress Droplet.
3. Click **Backups** on the left menu.
4. Select the most recent successful snapshot image.
5. Click **Create Droplet from Snapshot** to deploy a healthy clone.
6. Once deployed, note down the **New IPv4 Address**.

### Phase 3: Edge Routing Switch
1. Log into the **Cloudflare Dashboard**.
2. Go to **DNS** -> **Records**.
3. Locate the `A` record pointing to the old IP address.
4. Click **Edit**, swap the old IP with the **New IPv4 Address**, and ensure the cloud icon remains **Orange (Proxied)**.
5. Click **Save**.

---

## 🏃‍♂️ Scenario B: Dual Droplet Recovery (Active-Passive HA Failover)
*Use this section if running the dual-droplet architecture.*

### Phase 1: Failover Verification
1. Cloudflare Load Balancer handles traffic shifts automatically. Verify by visiting the live website.
2. Confirm the exact failure state of **Droplet 1** via the DigitalOcean console.

### Phase 2: Master Droplet Promotion (If Droplet 1 is permanently destroyed)
1. Since Droplet 2 is acting as the temporary active engine, log into **Droplet 2** via SSH.
2. Disable the outbound background syncing agent: `sudo systemctl stop lsyncd`.
3. Spin up a new blank droplet (**Droplet 3**) to serve as the new backup node.
4. Update the `/etc/lsyncd/lsyncd.conf.lua` on **Droplet 2** to target the new Droplet 3 IP address.
5. Restart the sync service on Droplet 2 to begin mirroring files to the new node: `sudo systemctl start lsyncd`.
6. Update the **Cloudflare Load Balancer Pool** settings to replace the dead Droplet 1 IP with the new Droplet 3 IP address.

---

## 📋 Post-Incident Review Protocol
After every emergency incident, the engineering team must document:
1. Root cause of the infrastructure crash.
2. Total downtime duration experienced by visitors.
3. Steps taken to resolve the blockages.
4. Adjustments required to prevent future structural issues.
