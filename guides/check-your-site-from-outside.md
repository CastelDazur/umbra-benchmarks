# Check your own website from the outside: six commands

Before you pay anyone for a security check, you can look at the basics yourself. These six checks read only what your site already shows to every visitor. They take about fifteen minutes.

**Run them only on a site you own or manage.** Replace `example.com` with your domain. The commands work on macOS, Linux and Git Bash on Windows. Check 5 uses `dig` and check 6 uses `jq`; both have an alternative if you do not have them.

## 1. When does the certificate expire?

```bash
echo | openssl s_client -servername example.com -connect example.com:443 2>/dev/null \
  | openssl x509 -noout -enddate
```

**Worry if** the date is less than two weeks away. Automatic renewal has probably failed, and visitors will soon see a browser warning instead of your site.

## 2. Does plain HTTP redirect to HTTPS?

```bash
curl -sI http://example.com | grep -iE '^(HTTP|location)'
```

**Good:** a `301` or `308` with a `Location` that starts with `https://`.

## 3. Which security headers are sent?

```bash
curl -sIL https://example.com | grep -iE '^(strict-transport|content-security|x-content-type|x-frame|referrer-policy|server|x-powered)'
```

**Good:** you see `Strict-Transport-Security` and `X-Content-Type-Options`, plus protection against framing (`X-Frame-Options`, or `frame-ancestors` inside `Content-Security-Policy`).
**Worth fixing:** `Server` or `X-Powered-By` shows an exact version number. It tells an attacker which known holes to try.

A missing header is rarely an emergency. The next check can be one.

## 4. Are private files public?

```bash
for p in .git/HEAD .env backup.zip backup.sql wp-config.php.bak; do
  echo "$p $(curl -s -o /dev/null -w '%{http_code}' https://example.com/$p)"
done
```

**Good:** `404` or `403` on every line.
**Look closer at any `200`.** Some sites answer `200` with a normal page for every address, so open the link to see what is really there. If it is a real `.env` file or a backup, remove it, then change every password and key that was inside. Removing the file alone is not enough: someone may already have a copy.

## 5. Can someone send email in your name?

```bash
dig +short TXT example.com | grep -i spf
dig +short TXT _dmarc.example.com
```

No `dig` on Windows? Use `nslookup -type=TXT _dmarc.example.com`.

**Good:** an SPF record exists and DMARC says `p=quarantine` or `p=reject`.
**Worth fixing:** there is no DMARC record, or it says `p=none`. With `p=none` you may receive reports, but you are not asking anyone to stop forged mail. Fake invoices sent in a company's name depend on this gap.

## 6. Is your software being attacked right now?

CISA, the US cybersecurity agency, publishes a list of vulnerabilities known to be used in real attacks. Search it for the software you run:

```bash
curl -s https://www.cisa.gov/sites/default/files/feeds/known_exploited_vulnerabilities.json \
  | jq -r '.vulnerabilities[] | select((.vendorProject + " " + .product) | test("wordpress"; "i")) | "\(.dateAdded) \(.cveID) \(.vulnerabilityName)"'
```

No `jq`? Search the [catalogue on the CISA website](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) instead.

Swap `wordpress` for your shop platform, plugin, VPN or router. **If you find a match,** compare the affected versions with yours and update first, before anything else on this page.

## What these checks do not tell you

A clean result means the front door looks closed. It says nothing about what happens after login: whether one customer can open another customer's order by changing a number in the address, or whether an ordinary user can reach an admin function. Those problems do not show from outside, and testing for them needs the owner's written permission.

## What to fix first

1. Private files that are public (check 4).
2. Software on the CISA list (check 6).
3. A certificate about to expire (check 1).
4. Email records (check 5).
5. Redirect and headers (checks 2 and 3).

## If you would rather have someone else look

The [free express check](https://castel.studio/services/c/security-check/?utm_source=github&utm_medium=guide&utm_campaign=outside-check) covers the same ground automatically. The paid diagnosis goes wider, and a person verifies every finding. You can see [how we test our own tools](../README.md) first, including what they missed.
