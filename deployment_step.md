# Host Two Websites on One AWS EC2 Instance

**Amazon Linux 2023 • Route 53 • Nginx • Let's Encrypt SSL/TLS**

## Lab Objective

Deploy two independent static websites using **one EC2 instance**. Route 53 resolves `main.piyush.live` and `blog.piyush.live` to the same Elastic IP. Nginx selects the correct website using the requested hostname. Certbot obtains and renews a trusted HTTPS certificate for both names.

| Item | Value |
|------|-------|
| Target domain | `piyush.live` |
| Main site | https://main.piyush.live |
| Blog site | https://blog.piyush.live |
| Platform | AWS EC2 – Amazon Linux 2023 (x86_64) |
| Region | N. Virginia (`us-east-1`) |

---

## 1. Architecture and Learning Outcomes

The two DNS names point to one EC2 Elastic IP. They do not need separate servers. Nginx listens on HTTP/HTTPS and uses `server_name` to map each hostname to a different document root.

| Component | Purpose |
|-----------|---------|
| Route 53 public hosted zone | Authoritative DNS management for `piyush.live` |
| A records | Map the `main` and `blog` hostnames to the EC2 Elastic IP |
| EC2 + Elastic IP | One stable public IPv4 address for the web server |
| Security group | Allows SSH from the administrator's IP and public HTTP/HTTPS |
| Nginx | Host-based virtual hosting for two separate sites |
| Let's Encrypt + Certbot | Issues and installs a publicly trusted TLS certificate for both hostnames |

### Final architecture

```
Browser
 |-- https://main.piyush.live ---- DNS A record ---+
 |                                                 |
 |-- https://blog.piyush.live ---- DNS A record ---+--> EC2 Elastic IP
                                                         |
                                                       Nginx
                                                        |-- main -> /var/www/main
                                                        +-- blog -> /var/www/blog
```

### What this lab demonstrates

- An **A record** maps a hostname to an IPv4 address; a CNAME maps a hostname to another hostname.
- A **hosted zone** contains the DNS records for a domain. Its **NS** records identify the authoritative name servers.
- **TTL** controls how long DNS resolvers may cache an answer, so changes are not always visible instantly.
- Nginx **virtual hosting** (server blocks) is separate from Route 53 routing policies.

---

## 2. Prerequisites

| Requirement | Value / check |
|-------------|---------------|
| Domain | `piyush.live` |
| DNS | The domain's registrar delegation points to the Route 53 hosted zone name servers |
| AWS Region | `us-east-1` (N. Virginia) |
| EC2 AMI | Amazon Linux 2023, 64-bit x86 |
| Instance type | `t3.micro` |
| Website content | Two folders of static HTML files |

> **Cost note:** AWS charges can apply for EC2 compute, EBS storage, public IPv4 / Elastic IP, Route 53 hosted zones and queries, and data transfer. Release unused Elastic IPs and delete temporary resources when the lab is finished.

---

## 3. Stage 1 – Launch the EC2 Instance

1. Open the AWS Console → **EC2 → Instances → Launch instances**.
2. Select the **Amazon Linux 2023** AMI, 64-bit x86.
3. Choose the **`t3.micro`** instance type.
4. Create a key pair (RSA, `.pem`) and store it securely. Never share it.
5. Select a public subnet and enable auto-assign public IPv4.
6. Create a security group with these inbound rules:

| Type | Port | Source | Reason |
|------|------|--------|--------|
| SSH | 22 | My IP only | Administration |
| HTTP | 80 | `0.0.0.0/0` | Public website and Let's Encrypt HTTP validation |
| HTTPS | 443 | `0.0.0.0/0` | Secure website traffic |

7. Launch the instance and wait until **Instance state = Running**.

![EC2 instance running](screenshots/01-ec2-instance-running.png)

---

## 4. Stage 2 – Allocate and Associate an Elastic IP

An automatically assigned public IPv4 address can change after an instance stop/start. An Elastic IP keeps the DNS records pointing to a stable address.

1. EC2 Console → **Network & Security → Elastic IPs → Allocate Elastic IP address**.
2. Select the allocated address → **Actions → Associate Elastic IP address**.
3. Choose the instance and its primary private IP, then associate.
4. Record the Elastic IP. This is the value for both Route 53 A records.

Elastic IP used in this lab: **`174.129.150.101`**

![Elastic IP allocated](screenshots/02-elastic-ip-allocated.png)

---

## 5. Stage 3 – Configure Route 53

### 5.1 Create the public hosted zone

Route 53 → **Hosted zones → Create hosted zone** → domain name `piyush.live`, type **Public hosted zone**.

Route 53 creates the **NS** and **SOA** records automatically. The four NS values must be set as the name servers at the domain registrar so Route 53 becomes the authoritative DNS.

![Hosted zone created](screenshots/03-route53-hosted-zone-created.png)

### 5.2 Create the A records

| Record name in hosted zone | Type | Value | Routing policy | TTL |
|----------------------------|------|-------|----------------|-----|
| `main` | A | `174.129.150.101` | Simple | 300 seconds |
| `blog` | A | `174.129.150.101` | Simple | 300 seconds |

![Route 53 A records](screenshots/04-route53-a-records.png)

### 5.3 DNS verification

```bash
nslookup main.piyush.live
nslookup blog.piyush.live
```

Both lookups return the Elastic IP `174.129.150.101`. If they do not, check the hosted zone, registrar NS delegation, spelling, and DNS propagation.

![nslookup DNS check](screenshots/06-nslookup-dns-check.png)

---

## 6. Stage 4 – Connect to EC2 and Install Nginx

Connect to the instance over SSH as `ec2-user`, then update packages and install Nginx:

```bash
sudo dnf update -y
sudo dnf install nginx -y
sudo systemctl enable --now nginx
sudo systemctl status nginx
```

![Update, install and start Nginx](screenshots/05-install-start-nginx.png)

---

## 7. Stage 5 – Create Two Separate Website Directories

```bash
sudo mkdir -p /var/www/main
sudo mkdir -p /var/www/blog
```

![Website directories under /var/www](screenshots/07-var-www-directories.png)

### Main site

```bash
cd /var/www/main
sudo nano index.html
```

![Open index.html in /var/www/main](screenshots/08-main-folder-nano.png)

```html
<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>Piyush Cloud</title>
</head>
<body>
  <h1>Welcome to Piyush Cloud</h1>
  <h2>Main Website</h2>
  <p>Hosted on AWS EC2 with Nginx and Route 53.</p>
</body>
</html>
```

![Main site index.html](screenshots/09-main-index-html.png)

### Blog site

```bash
cd /var/www/blog
sudo nano index.html
```

![Open index.html in /var/www/blog](screenshots/10-blog-folder-nano.png)

```html
<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>Piyush Blog</title>
</head>
<body>
  <h1>Welcome to My Blog</h1>
  <h2>Cloud Computing Blog</h2>
  <p>This is a separate website on the same EC2 instance.</p>
</body>
</html>
```

![Blog site index.html](screenshots/11-blog-index-html.png)

Give Nginx read access to both folders:

```bash
sudo chmod -R 755 /var/www/main /var/www/blog
```

---

## 8. Stage 6 – Configure Nginx Virtual Hosts

Nginx selects a server block based on the `Host` header sent by the browser. Each server block points to a different website root.

### Main site configuration

```bash
cd /etc/nginx/conf.d
sudo nano main.conf
```

![Open main.conf](screenshots/12-conf-d-main-conf-cmd.png)

```nginx
server {
    listen 80;
    server_name main.piyush.live;

    root /var/www/main;
    index index.html;

    location / {
        try_files $uri $uri/ =404;
    }
}
```

![main.conf](screenshots/13-main-conf.png)

### Blog site configuration

```bash
sudo nano blog.conf
```

![Open blog.conf](screenshots/14-conf-d-blog-conf-cmd.png)

```nginx
server {
    listen 80;
    server_name blog.piyush.live;

    root /var/www/blog;
    index index.html;

    location / {
        try_files $uri $uri/ =404;
    }
}
```

![blog.conf](screenshots/15-blog-conf.png)

### Test the configuration and reload Nginx

```bash
sudo nginx -t
sudo systemctl reload nginx
```

**Expected result:** `http://main.piyush.live` shows the main site and `http://blog.piyush.live` shows the blog site. If both show the same page, verify the `server_name` values, DNS records, and that both configuration files are loaded.

---

## 9. Stage 7 – Install SSL/TLS Certificates with Let's Encrypt and Certbot

TLS encrypts traffic between the browser and the server, authenticates the website's hostname, and protects data from interception or modification. A certificate is issued for hostnames, not for an EC2 IP address.

### Certificate plan

| Item | Configuration |
|------|---------------|
| Certificate authority | Let's Encrypt (publicly trusted CA) |
| ACME client | Certbot |
| Names on certificate | `main.piyush.live` and `blog.piyush.live` |
| Validation method | HTTP-01 via port 80, using the Certbot Nginx plugin |
| HTTPS port | 443 |
| Renewal | Automated renewal timer; verify with `certbot renew --dry-run` |

> **Before requesting:** both DNS names must resolve publicly to this EC2 instance, inbound TCP 80 and 443 must be allowed, and the HTTP sites must already work.

### 9.1 Install Certbot

```bash
sudo dnf install certbot python3-certbot-nginx -y
```

![Install Certbot](screenshots/16-install-certbot.png)

### 9.2 Request one certificate covering both hostnames

```bash
sudo certbot --nginx -d main.piyush.live -d blog.piyush.live
```

Certbot asks for an email address, the Terms of Service agreement, and then:
- obtains the certificate for both names,
- saves it under `/etc/letsencrypt/live/main.piyush.live/`,
- deploys it into `/etc/nginx/conf.d/main.conf` and `/etc/nginx/conf.d/blog.conf`,
- sets up automatic renewal (this certificate expires on **2027-03-15**).

![Certbot enabling HTTPS](screenshots/17-certbot-https-enabled.png)

### 9.3 Verify HTTPS

```bash
sudo nginx -t
sudo systemctl reload nginx
curl -I https://main.piyush.live
curl -I https://blog.piyush.live
```

Both return `HTTP/1.1 200 OK` from `nginx`.

![curl HTTPS check](screenshots/18-curl-https-check.png)

### 9.4 Certificate files

```bash
sudo certbot certificates
sudo ls -l /etc/letsencrypt/live/
```

| File | Purpose |
|------|---------|
| `fullchain.pem` | Server certificate plus intermediate chain; used as `ssl_certificate` |
| `privkey.pem` | Private key; must stay secret |
| `cert.pem` | The leaf/server certificate |
| `chain.pem` | Intermediate certificate chain |

> **Private key security:** never share, email, publish, or commit `privkey.pem`.

### 9.5 Automatic renewal

```bash
sudo systemctl list-timers | grep -i certbot
sudo certbot renew --dry-run
```

---

## 10. Stage 8 – Final Output

### Main website – https://main.piyush.live

![Main website](screenshots/19-main-site-output.png)

### Blog website – https://blog.piyush.live

![Blog website](screenshots/20-blog-site-output.png)

### Final verification checklist

| Check | Command / action | Expected result | Status |
|-------|------------------|-----------------|--------|
| EC2 | AWS Console → Instances | Running | ✅ |
| Elastic IP | EC2 → Elastic IPs | Allocated and associated with the instance | ✅ |
| DNS main | `nslookup main.piyush.live` | Returns the Elastic IP | ✅ |
| DNS blog | `nslookup blog.piyush.live` | Returns the same Elastic IP | ✅ |
| Main HTTPS | `curl -I https://main.piyush.live` | `200 OK` | ✅ |
| Blog HTTPS | `curl -I https://blog.piyush.live` | `200 OK` | ✅ |
| Certificate | Certbot output | Both names included; expires 2027-03-15 | ✅ |
| Renewal | `sudo certbot renew --dry-run` | Renewal simulation succeeds | ⬜ run to confirm |

---

## 11. Troubleshooting Commands

| Purpose | Command |
|---------|---------|
| Nginx syntax | `sudo nginx -t` |
| Nginx service | `sudo systemctl status nginx` |
| Nginx recent logs | `sudo journalctl -u nginx -n 50 --no-pager` |
| Nginx error log | `sudo tail -n 50 /var/log/nginx/error.log` |
| Listening ports | `sudo ss -tulpn \| grep -E ':80\|:443'` |
| DNS A record | `nslookup main.piyush.live` |
| DNS name servers | `nslookup -type=NS piyush.live` |
| Certificate details | `sudo certbot certificates` |
| Renewal test | `sudo certbot renew --dry-run` |

### Common SSL errors

| Symptom | Likely cause / check |
|---------|----------------------|
| NXDOMAIN | DNS record missing, wrong hosted zone, or registrar NS delegation not pointing to this zone |
| Connection timed out | Security group, subnet route, network ACL, or host firewall |
| HTTP-01 validation failed | Port 80 blocked, or the hostname reaches a different server |
| Certificate name mismatch | The certificate does not include the exact hostname used in the browser |
| Too many requests | Let's Encrypt rate limits; use the staging environment while testing |

---

## 12. Deployment Record

| Item | Value |
|------|-------|
| AWS Region | `us-east-1` (N. Virginia) |
| EC2 Instance ID | `i-08d481fce2604c9e0` |
| Instance type | `t3.micro` |
| Elastic IP | `174.129.150.101` |
| Route 53 hosted zone ID | `Z10150822CYBYPYC31TPW` |
| Main website test | Pass |
| Blog website test | Pass |
| Certificate expiry | 2027-03-15 (auto-renewal configured by Certbot) |

---

## 13. Cleanup and Cost Control

- Back up any website files or configuration you want to keep.
- Stop or terminate the EC2 instance when the lab is finished. Stopping may still leave EBS storage charges.
- Release the Elastic IP if it is no longer required.
- Keep or delete the Route 53 hosted zone deliberately. Before deleting it, make sure the domain no longer delegates to its name servers.

## Key Learnings

- One server can host many websites using Nginx **server blocks** and `server_name` matching.
- An **Elastic IP** keeps the DNS records valid after instance restarts.
- **Route 53 A records** map subdomains to the server's IP address.
- **Certbot** issues free certificates, edits the Nginx configuration and sets up auto-renewal.
- `nginx -t` checks the configuration before a reload, which avoids downtime.

## References

- [Amazon EC2 – Elastic IP addresses](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/elastic-ip-addresses-eip.html)
- [Route 53 – Working with hosted zones](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/hosted-zones-working-with.html)
- [Nginx – Beginner's guide](https://nginx.org/en/docs/beginners_guide.html)
- [Certbot – Instructions](https://certbot.eff.org/instructions)
- [Let's Encrypt – Challenge types](https://letsencrypt.org/docs/challenge-types/)