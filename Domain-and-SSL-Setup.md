# Domain & SSL Setup

This project uses Traefik with Let's Encrypt for automatic SSL/TLS certificate management via Cloudflare DNS challenge.

## Why You Need a Domain

This framework requires a domain name for:

- ✅ **Secure HTTPS access** to all web services
- ✅ **Automatic certificate renewal** (no manual management)
- ✅ **Centralized access** via service-specific subdomains
- ✅ **Professional setup** with proper encryption

## Architecture

```
Internet/Local Network
         ↓
    Traefik (443)
         ↓
   ┌─────┴─────┐
   ↓           ↓
Services    Certificates
(Docker)    (Let's Encrypt via Cloudflare DNS)
```

**Services accessible via subdomains:**

- `https://yourdomain.com` - Homepage dashboard
- `https://portainer.yourdomain.com` - Container management
- `https://traefik.yourdomain.com` - Traefik dashboard
- `https://openwebui.yourdomain.com` - LLM interface
- `https://qdrant.yourdomain.com` - Vector database

## Cloudflare DNS Challenge Benefits

Using Cloudflare DNS challenge for Let's Encrypt:

✅ **No public exposure** - Ports 80/443 don't need internet access
✅ **Works behind NAT/firewall** - Perfect for homelabs
✅ **Wildcard certificates** - Single cert for all subdomains
✅ **Private homelab** - Valid SSL without public access

## Setup Guide

### Step 1: Register Domain

1. **Purchase a domain** from any registrar:
    - Namecheap
    - Google Domains
    - Cloudflare Registrar
    - Any other registrar

**Cost**: Typically $10-15/year for `.com` domains.

### Step 2: Set Up Cloudflare

1. **Create Cloudflare account** at [cloudflare.com](https://www.cloudflare.com/) (free tier is sufficient)
2. **Add your domain** to Cloudflare:
    - Dashboard → Add a Site
    - Enter your domain name
    - Select Free plan
3. **Update nameservers** at your registrar:
    - Cloudflare provides nameserver addresses (e.g., `ns1.cloudflare.com`)
    - Go to your domain registrar's DNS settings
    - Replace existing nameservers with Cloudflare's
4. **Wait for DNS propagation** (typically 1-24 hours)

**Resources:**

- [Cloudflare - Add a Site](https://developers.cloudflare.com/fundamentals/setup/account-setup/add-site/)

### Step 3: Create Cloudflare API Token

Traefik needs an API token to create DNS records for certificate validation.

1. **Go to Cloudflare Dashboard**:
    - Click your profile icon (top right)
    - Select "My Profile"
    - Go to "API Tokens"

2. **Create Token**:
    - Click "Create Token"
    - Use "Edit zone DNS" template (recommended)
    - Or create custom token

3. **Configure Token Permissions**:

    ```
    Permissions:
      Zone → DNS → Edit

    Zone Resources:
      Include → Specific zone → yourdomain.com

    (Optional) Client IP Address Filtering:
      Your server's IP address
    ```

4. **Create and Save Token**:
    - Click "Continue to summary"
    - Click "Create Token"
    - **SAVE THE TOKEN** (shown only once!)
    - Copy to a secure location

**Resources:**

- [Cloudflare API Token Creation](https://developers.cloudflare.com/fundamentals/api/get-started/create-token/)

### Step 4: Configure This Project

#### Store API Token Securely

```bash
cd /srv/compose/panel

# Create secret directory if it doesn't exist
mkdir -p secret

# Store Cloudflare API token (gitignored)
echo "your_cloudflare_api_token_here" > secret/cf_dns.secret

# Secure the file
chmod 600 secret/cf_dns.secret
```

**Security Note**: The `secret/` directory is in `.gitignore` and won't be committed to version control.

#### Configure Environment

Edit `/srv/compose/panel/.env.local`:

```bash
# Domain and Email for Let's Encrypt
ACME_DOMAIN=yourdomain.com
ACME_EMAIL=your@email.com

# Cloudflare secret file location
CF_DNS_SECRET_FILE=./secret/cf_dns.secret
```

Or set globally during installation:

```bash
cd /srv/compose/utils
sudo python3 systemd.py install \
  --acme-domain yourdomain.com \
  --acme-email your@email.com
```

### Step 5: Verify Configuration

```bash
# Check that secret file exists
ls -la /srv/compose/panel/secret/cf_dns.secret

# Verify permissions (should be 600 or -rw-------)
stat /srv/compose/panel/secret/cf_dns.secret

# Start Traefik
sudo composectl start panel

# Check Traefik logs for certificate requests
sudo composectl logs panel | grep -i certificate
```

### Step 6: Test SSL Certificates

1. **Wait for Traefik to start** (~30 seconds)
2. **Check certificate status**:

    ```bash
    # View Traefik dashboard
    https://traefik.yourdomain.com
    # Check HTTP Routers and Certificates sections
    ```

3. **Test HTTPS access**:

    ```bash
    curl -I https://yourdomain.com
    # Should return 200 OK with valid SSL
    ```

4. **Verify certificate details**:
    ```bash
    openssl s_client -connect yourdomain.com:443 -servername yourdomain.com
    # Check issuer: Let's Encrypt Authority
    ```

## DNS Configuration

### A Records (Required)

Point your domain to your server's IP:

```
Type: A
Name: @
Content: your.server.ip.address
TTL: Auto
Proxy status: DNS only (gray cloud)
```

### CNAME Records (For Services)

Create CNAME records for each service subdomain:

```
Type: CNAME
Name: portainer
Content: yourdomain.com
TTL: Auto
Proxy status: DNS only (gray cloud)

Type: CNAME
Name: traefik
Content: yourdomain.com
...
```

**Or use Wildcard** (simpler):

```
Type: A
Name: *
Content: your.server.ip.address
TTL: Auto
Proxy status: DNS only (gray cloud)
```

### Proxy Status: DNS Only vs Proxied

- **DNS only (gray cloud)**: Recommended for homelab
    - Direct connection to your server
    - Traefik handles SSL
    - No Cloudflare WAF/CDN

- **Proxied (orange cloud)**: Optional for public services
    - Traffic goes through Cloudflare
    - Cloudflare provides DDoS protection and CDN
    - May have issues with Let's Encrypt DNS challenge

**Recommendation**: Use **DNS only** (gray cloud) for homelab deployments.

## Troubleshooting

### Certificate Not Generating

**Check Traefik logs:**

```bash
sudo composectl logs panel | grep -i acme
sudo composectl logs panel | grep -i certificate
```

**Common issues:**

1. **Invalid API token**:
    - Verify token in `/srv/compose/panel/secret/cf_dns.secret`
    - Check token has "Zone → DNS → Edit" permission
    - Regenerate token if expired

2. **DNS not propagated**:
    - Wait 1-24 hours after changing nameservers
    - Verify with: `dig yourdomain.com`
    - Check Cloudflare dashboard shows "Active"

3. **Rate limiting**:
    - Let's Encrypt has rate limits (5 certs per domain per week)
    - Wait or use staging environment for testing

### DNS Resolution Fails

```bash
# Test DNS resolution
dig yourdomain.com
nslookup yourdomain.com

# Verify Cloudflare nameservers
dig NS yourdomain.com
```

### Traefik Won't Start

```bash
# Check Traefik configuration
sudo composectl logs panel

# Verify compose file
cd /srv/compose/panel
compose config

# Check network exists
docker network ls | grep proxy
```

### Certificate Expired or Invalid

```bash
# Force certificate renewal
# 1. Stop Traefik
sudo composectl stop panel

# 2. Remove acme.json
sudo rm /srv/compose/panel/data/traefik/acme.json

# 3. Restart Traefik
sudo composectl start panel

# 4. Check logs
sudo composectl logs panel
```

## Advanced Configuration

### Using Let's Encrypt Staging

For testing, use staging environment to avoid rate limits:

Edit `/srv/compose/panel/compose.yaml`:

```yaml
services:
    traefik:
        command:
            - --certificatesresolvers.letsencrypt.acme.caserver=https://acme-staging-v02.api.letsencrypt.org/directory
```

**Remember**: Staging certificates won't be trusted by browsers (expected).

### Wildcard Certificates

Traefik automatically requests wildcard certificates (`*.yourdomain.com`) when using DNS challenge.

Verify in Traefik dashboard:

- Go to `https://traefik.yourdomain.com`
- Check "Certificates" section
- Look for `*.yourdomain.com`

### Multiple Domains

To support multiple domains:

1. Add additional domains to Cloudflare
2. Create API tokens for each domain
3. Configure Traefik with multiple certificate resolvers

See: [Traefik Multi-Domain Setup](https://doc.traefik.io/traefik/https/acme/)

## Security Best Practices

✅ **Secure API token**: Use `chmod 600` on secret files
✅ **Rotate tokens**: Periodically regenerate Cloudflare API tokens
✅ **Limit permissions**: Use minimum required permissions (Zone DNS Edit only)
✅ **Gitignore secrets**: Never commit `secret/` directory
✅ **Monitor logs**: Watch Traefik logs for unauthorized access attempts
✅ **Use strong passwords**: For Traefik dashboard and other services

## Resources

### Official Documentation

- [Traefik Let's Encrypt](https://doc.traefik.io/traefik/https/acme/)
- [Traefik Cloudflare DNS Challenge](https://doc.traefik.io/traefik/https/acme/#dnschallenge)
- [Cloudflare API Tokens](https://developers.cloudflare.com/fundamentals/api/get-started/create-token/)
- [Let's Encrypt DNS Challenge](https://letsencrypt.org/docs/challenge-types/#dns-01-challenge)

### Useful Tools

- [SSL Labs Server Test](https://www.ssllabs.com/ssltest/) - Test SSL configuration
- [Let's Debug](https://letsdebug.net/) - Debug Let's Encrypt issues
- [DNS Checker](https://dnschecker.org/) - Verify DNS propagation

---

**Next Steps:**

- [Quick Start Guide](Quick-Start) - Complete installation
- [Configuration Management](Configuration-Management) - Environment setup
- [Core Infrastructure](Core-Infrastructure) - Traefik detailed configuration
