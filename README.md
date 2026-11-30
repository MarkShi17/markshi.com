# markshi.com

Minimal personal landing page for Mark Shi.

## Local preview

```bash
python3 -m http.server 8000
```

Then open [http://localhost:8000](http://localhost:8000).

## Deploy to GitHub Pages

1. Create a public repo on GitHub (e.g. `MarkShi17/markshi.com`) and push:
   ```bash
   git add .
   git commit -m "Initial site"
   gh repo create markshi.com --public --source=. --remote=origin --push
   ```
2. In the GitHub repo: **Settings → Pages → Build and deployment**:
   - Source: **Deploy from a branch**
   - Branch: `main` / `(root)`
   - Custom domain: `markshi.com` (already set via `CNAME`)
   - Check **Enforce HTTPS** once DNS propagates.

## Namecheap DNS Setup (GitHub Pages + Forward Email)

In Namecheap → **Domain List → Manage (`markshi.com`) → Advanced DNS**:

### 1. Host Records (Website + Email Auth)

| Type | Host | Value | TTL |
| --- | --- | --- | --- |
| `A Record` | `@` | `185.199.108.153` | Automatic |
| `A Record` | `@` | `185.199.109.153` | Automatic |
| `A Record` | `@` | `185.199.110.153` | Automatic |
| `A Record` | `@` | `185.199.111.153` | Automatic |
| `CNAME Record` | `www` | `MarkShi17.github.io.` | Automatic |
| `TXT Record` | `@` | `v=spf1 include:forwardemail.net ~all` | Automatic |
| `TXT Record` | `_dmarc` | `v=DMARC1; p=none; rua=mailto:dmarc@markshi.com` | Automatic |
| `TXT Record` | *(from Forward Email)* | *(your DKIM `fe-..._domainkey` / `default._domainkey` TXT value from Forward Email → Domains → `markshi.com` → Settings → Outbound SMTP)* | Automatic |

*(Remove any default Namecheap Parking / URL Redirect records on `@` or `www` first.)*

### 2. Mail Settings (Forward Email MX Records)

Scroll down to **Mail Settings** in Namecheap Advanced DNS, change the dropdown to **Custom MX**, and add:

| Host | Value | Priority | TTL |
| --- | --- | --- | --- |
| `@` | `mx1.forwardemail.net` | `10` | Automatic |
| `@` | `mx2.forwardemail.net` | `20` | Automatic |
