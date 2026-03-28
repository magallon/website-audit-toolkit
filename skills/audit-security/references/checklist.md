# Pre-Launch Security Checklist

## Critical — Fix Before Launch
- [ ] No API keys, secrets, or credentials in JS or HTML files
- [ ] HTTPS active with redirect from HTTP
- [ ] `X-Frame-Options: DENY` configured
- [ ] `Options -Indexes` active — no directory listing
- [ ] Demo does not use `innerHTML` with unsanitized webhook responses
- [ ] Webhook has CORS configured with specific domain, not wildcard `*`
- [ ] No `.env` or config files accessible in `public_html`

## High — Fix Before Launch
- [ ] CSP (Content-Security-Policy) configured with specific domains
- [ ] HSTS (Strict-Transport-Security) configured
- [ ] `X-Content-Type-Options: nosniff` configured
- [ ] File permissions correct (644 files, 755 directories)
- [ ] Demo input validation (empty, max length)
- [ ] Error messages generic — no technical information exposed

## Medium — Fix in First Week
- [ ] `Referrer-Policy` configured
- [ ] `Permissions-Policy` disables unused APIs
- [ ] Client-side rate limiting on demo
- [ ] Hotlinking protection for resources
- [ ] `.htaccess` blocks sensitive file extensions
- [ ] Development comments removed from production code

## Verification
- [ ] Run https://securityheaders.com — target minimum grade B
- [ ] Open DevTools → Sources and review all JS files for sensitive strings
- [ ] Try accessing `https://[domain]/.env` — must return 403
- [ ] Try accessing `https://[domain]/assets/` — must return 403
- [ ] Review webhook response headers in DevTools → Network → verify CORS

## Tools Reference

| Tool | Use | Free |
|------|-----|------|
| securityheaders.com | Verify security headers and get grade | ✅ |
| SSL Labs (ssllabs.com/ssltest) | Verify SSL/TLS configuration | ✅ |
| Mozilla Observatory | Complete header and config analysis | ✅ |
| DevTools → Network | Verify webhook CORS headers | ✅ |
| DevTools → Sources | Review JS for sensitive strings | ✅ |