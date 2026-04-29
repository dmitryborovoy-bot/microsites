# 🌐 DNS Setup Instructions for Micro-Sites

**Generated:** 2026-04-29
**Status:** All 8 micro-sites deployed to Vercel as `*.vercel.app` URLs.
To make them accessible at their custom domains, follow the steps below.

---

## ⚠️ Important Background

All 8 domains are currently registered through **Squarespace Domains** (your account at `account.squarespace.com/domains`). Their DNS is managed in Squarespace, NOT in Vercel.

There are **2 ways** to point a Squarespace domain to a Vercel deployment:

### Method A: Add domain in Vercel + change DNS in Squarespace (RECOMMENDED)
- Vercel handles SSL automatically
- You keep DNS in Squarespace
- Only A/CNAME records change, nameservers stay at Squarespace
- **This is what we'll do for each domain below**

### Method B: Transfer domain to Vercel
- Not recommended — Squarespace already works fine, no benefit to transfer

---

## 📋 Per-Domain Setup (do this for each of 8 domains)

### Step 1: Find the Vercel deployment URL

Each micro-site has a unique `*.vercel.app` URL. Find it in:
- Vercel dashboard: https://vercel.com/pepper-and-pepper-inc
- OR see `~/MICROSITES_NIGHT_REPORT.md` for the complete list

### Step 2: Add domain to Vercel project

In Vercel dashboard for the project:
1. Go to **Settings → Domains**
2. Click **Add Domain**
3. Enter the custom domain (e.g., `quicktruckinsure.com`)
4. Vercel will show you DNS records needed (typically A or CNAME)
5. **Copy the records** — you'll paste them in Squarespace next

### Step 3: Configure DNS in Squarespace

1. Log in to https://account.squarespace.com/domains
2. Click on the domain
3. Go to **DNS Settings**
4. **Delete** existing A/CNAME records that point to Squarespace parking page
5. **Add** the records Vercel gave you (typically):
   - For root domain (`example.com`): A record → `76.76.21.21`
   - For `www` subdomain: CNAME → `cname.vercel-dns.com`

### Step 4: Wait for SSL certificate

- DNS propagation: 5-60 minutes
- Vercel auto-issues Let's Encrypt SSL once DNS is live
- Check status in Vercel dashboard → Settings → Domains

### Step 5: Verify

```bash
# Test DNS resolution
dig quicktruckinsure.com +short
# Should return 76.76.21.21

# Test HTTPS
curl -I https://quicktruckinsure.com
# Should return 200
```

---

## 🎯 Specific DNS records per domain

After running deployment, the night report will list each Vercel project URL. For each, here's the standard pattern to apply in Squarespace:

| Domain | Record Type | Host | Points To |
|---|---|---|---|
| quicktruckinsure.com | A | @ | 76.76.21.21 |
| quicktruckinsure.com | CNAME | www | cname.vercel-dns.com |
| quick-truck-insure.com | A | @ | 76.76.21.21 |
| quick-truck-insure.com | CNAME | www | cname.vercel-dns.com |
| truck-safe-insure.com | A | @ | 76.76.21.21 |
| truck-safe-insure.com | CNAME | www | cname.vercel-dns.com |
| trucksafeinsure.net | A | @ | 76.76.21.21 |
| trucksafeinsure.net | CNAME | www | cname.vercel-dns.com |
| trucksaferinsure.com | A | @ | 76.76.21.21 |
| trucksaferinsure.com | CNAME | www | cname.vercel-dns.com |
| truckssafeinsure.com | A | @ | 76.76.21.21 |
| truckssafeinsure.com | CNAME | www | cname.vercel-dns.com |
| trucksafeinsure.org | A | @ | 76.76.21.21 |
| trucksafeinsure.org | CNAME | www | cname.vercel-dns.com |
| deadline-safe.com | A | @ | 76.76.21.21 |
| deadline-safe.com | CNAME | www | cname.vercel-dns.com |

**Note:** Vercel may show slightly different IP address (76.76.21.21 is current as of 2026). Always use whatever Vercel dashboard shows you — they may rotate.

---

## 🚨 Things to NOT do

1. **DO NOT** change nameservers in Squarespace (NS records). Keep them at Squarespace.
2. **DO NOT** delete MX records if any exist (those are for email).
3. **DO NOT** remove TXT records (SPF, DKIM, DMARC, domain verification).
4. **DO NOT** transfer the domain to Vercel — no benefit.
5. **DO NOT** enable Cloudflare proxy on these domains — Vercel SSL won't work.

---

## ⏱️ Timing estimate

- 5 minutes per domain (Vercel + Squarespace)
- 30-60 min total for all 8 domains
- + 5-60 min DNS propagation per domain (usually faster)

Best to do them all in one session to avoid context switching.

---

## 🔍 Verification checklist (after all DNS configured)

```bash
# Run this script to test all 8 domains at once
for domain in quicktruckinsure.com quick-truck-insure.com truck-safe-insure.com \
              trucksafeinsure.net trucksaferinsure.com truckssafeinsure.com \
              trucksafeinsure.org deadline-safe.com; do
  status=$(curl -s -o /dev/null -w "%{http_code}" "https://$domain")
  echo "$domain: HTTP $status"
done
```

All should return `200`.

---

## 🆘 Troubleshooting

### "Invalid Configuration" in Vercel after adding domain
- Wait 10 min for Squarespace DNS to propagate
- Verify A record points to exactly `76.76.21.21` (not Squarespace's old IP)

### "SSL Pending" stuck
- Disable Squarespace's "Forwarding" if enabled
- Disable any HTTPS-only enforcement at domain level
- Check `/.well-known/acme-challenge/` is accessible

### Domain shows Squarespace parking page
- DNS still cached — wait, then `dig domain.com +short` should show 76.76.21.21
- Clear browser DNS cache: chrome://net-internals/#dns

### Email broken after DNS changes
- You probably deleted MX records by accident — restore from Squarespace history
- These domains shouldn't have email (they're for sites only), but double-check

---

## 📞 Need help?

If anything breaks:
1. Roll back: re-add Squarespace's original A records
2. The Vercel deploys remain accessible at `*.vercel.app` URLs regardless of DNS
3. No risk to safebridgeinsurance.com / truckernavi.com / insurance.truckernavi.com — those are managed separately

Generated by Claude on 2026-04-29.
