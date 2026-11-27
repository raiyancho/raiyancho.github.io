# Moving this site to raiyanchoudhury.com

Order matters: point the domain at GitHub first, then switch the site over. Switching first would make
https://raiyancho.github.io/ redirect to a domain that does not work yet.

## 1. Buy the domain (you)

Buy `raiyanchoudhury.com` at a registrar (Cloudflare Registrar, Porkbun or Namecheap). Turn on auto-renew and
the free WHOIS privacy. Skip paid extras: GitHub provides HTTPS for free, and you do not need their hosting.

## 2. Verify the domain with GitHub (you, 5 minutes; protects it from being claimed by someone else's site)

GitHub → your avatar → Settings → Pages → "Add a domain" → enter `raiyanchoudhury.com`. GitHub shows a TXT
record; add it at your registrar's DNS page exactly as shown (name like `_github-pages-challenge-raiyancho`,
plus a random value), wait a few minutes, then click Verify.

## 3. Add the DNS records (you, 10 minutes)

At the registrar's DNS page, delete any default "parking" A or CNAME records for the bare domain and `www`, then add:

| Type | Name | Value |
|---|---|---|
| A | `@` (the bare domain) | `185.199.108.153` |
| A | `@` | `185.199.109.153` |
| A | `@` | `185.199.110.153` |
| A | `@` | `185.199.111.153` |
| AAAA | `@` | `2606:50c0:8000::153` |
| AAAA | `@` | `2606:50c0:8001::153` |
| AAAA | `@` | `2606:50c0:8002::153` |
| AAAA | `@` | `2606:50c0:8003::153` |
| CNAME | `www` | `raiyancho.github.io` |

These are GitHub Pages' published addresses (checked 27 Nov 2026). On Cloudflare, set each record to
"DNS only" (grey cloud), not "Proxied", so GitHub can issue the HTTPS certificate.

Check from a terminal once they are saved (usually minutes, occasionally a few hours):

    dig +short raiyanchoudhury.com A        # should list the four 185.199.x.153 addresses
    dig +short www.raiyanchoudhury.com      # should show raiyancho.github.io

## 4. Switch the site over (Claude can do this once step 3 resolves)

    gh api -X PUT repos/raiyancho/raiyancho.github.io/pages -f cname=raiyanchoudhury.com
    # wait for GitHub's DNS check and certificate (usually under an hour), then:
    gh api -X PUT repos/raiyancho/raiyancho.github.io/pages -F https_enforced=true

GitHub then serves the site at https://raiyanchoudhury.com/ and redirects `www` and the old
https://raiyancho.github.io/ address to it. Project sites follow automatically: for example
https://raiyanchoudhury.com/world-economy-atlas/, with the old github.io links redirecting.

## 5. After the switch

- Update the `homepage` field of each project repository and the og:image URL in `index.html` to the new domain.
- Put the new address on LinkedIn, your resume and GitHub profile.
