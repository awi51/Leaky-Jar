# Leaky-Jar
Intigriti's June Bonus challenge by ProxyNomadd

# Leaky Jar — Intigriti June 2026 Bonus Challenge Submission

> **Captured flag:** `INTIGRITI{019ef404-1e44-7748-bdcf-ca7b12dbfee0}`
> **Challenge:** Leaky Jar (`https://leakyjar.intigriti.io`)
> **Author:** ProxyNomadd
> **Vulnerability class:** CWE-352 — Cross-Site Request Forgery

---

## 📋 Form fields — copy/paste guide

| Form field | Value |
|---|---|
| **Title** | One-click CSRF on `/share` discloses entire private recipe box of the Master Baker (flag leak) |
| **Asset** | `https://leakyjar.intigriti.io` (Tier 2) |
| **Endpoint / vulnerable component** | `POST https://leakyjar.intigriti.io/share` |
| **Type** | CWE-352 Cross-Site Request Forgery (Other) |
| **CVSS vector** | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:P/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N` |
| **IP address used for testing** | *(use the "Fetch my IP" button — recommended)* |

The three large text fields (Proof of Concept, Impact, Recommended Solution) are provided as ready-to-paste blocks below.

---

## 🎯 CVSS v4.0 — selector-by-selector

Paste these selections one by one into the Intigriti CVSS calculator:

**Exploitability Metrics**
- Attack Vector (AV): **Network**
- Attack Complexity (AC): **Low**
- Attack Requirements (AT): **None**
- Privileges Required (PR): **None**
- User Interaction (UI): **Passive**

**Vulnerable System Impact**
- Confidentiality (VC): **High**
- Integrity (VI): **High**
- Availability (VA): **None**

**Subsequent System Impact**
- Confidentiality (SC): **None**
- Integrity (SI): **None**
- Availability (SA): **None**

**Rationale:** Network-reachable, no privileges needed, the admin bot only has to *load* an attacker-controlled URL (passive UI). Confidentiality is High because the entire private vault — including the secret recipe holding the flag — is disclosed. Integrity is High because the same class of CSRF on `/vault/add` lets an attacker write arbitrary recipes into the victim's vault (demonstrated in the PoC screenshot as "ATTACKER CONTROLLED RECIPE" entries).

---

## 📝 Proof of Concept / description — *paste into the PoC field*

```
# Summary

The /share endpoint on https://leakyjar.intigriti.io is a state-changing POST
that allows any authenticated user to grant another baker full read access to
their private recipe box. It has no CSRF protection of any kind, and the
application's session cookie is set with SameSite=None, so a cross-site page
can force the victim's browser to perform the share on the attacker's behalf.

By submitting an attacker-controlled URL to the Master Baker via the
/submit ("Report a recipe") endpoint, the admin bot — while authenticated as
the "admin" account — visits the page, auto-submits a hidden CSRF form, and
shares its private vault with the attacker account. The attacker then logs in
and reads the entire admin vault, which contains the flag inside the recipe
titled "Master Baker's Secret Recipe".

# Captured flag

INTIGRITI{019ef404-1e44-7748-bdcf-ca7b12dbfee0}

# Vulnerable endpoint

  Method : POST
  URL    : https://leakyjar.intigriti.io/share
  Body   : username=<target_baker>          (14 bytes — no token of any kind)
  Auth   : session cookie (SameSite=None; Secure)

# Why it is exploitable cross-site

Three independent server- and cookie-side weaknesses combine into a one-click
(actually zero-click for the victim — they just have to load a URL) CSRF:

  1. No anti-CSRF token. The only field in the request body is `username`.
     There is no synchronizer token, no double-submit cookie, no per-request
     nonce in the form, and no custom request header required.

  2. No Origin / Referer validation. The same request is accepted whether it
     originates from leakyjar.intigriti.io or from https://evil.com:

       $ curl -i -X POST https://leakyjar.intigriti.io/share \
              -b "session=<victim_session>" \
              -d "username=alubhai" \
              -H "Content-Type: application/x-www-form-urlencoded" \
              -H "Origin: https://evil.com" \
              -H "Referer: https://evil.com/"
       HTTP/2 302
       location: /vault
       ...

  3. SameSite=None on the session cookie. Application → Cookies in DevTools
     shows the session cookie has SameSite "None" (and the Secure flag). That
     explicitly opts the cookie into cross-site top-level POST requests, so
     a browser that loads an attacker page will send it on the cross-origin
     form submit.

# Attacker payload (single HTML file)

  <!DOCTYPE html>
  <html>
    <body>
      <h1>Loading cookie recipe...</h1>
      <form id="x" action="https://leakyjar.intigriti.io/share" method="POST">
        <input type="hidden" name="username" value="alubhai">
      </form>
      <script>document.getElementById('x').submit();</script>
    </body>
  </html>

"alubhai" is the attacker's own account; replace with any account the
attacker controls. The page is the entire exploit — no further interaction
from the victim is required after they load it.

# Delivery (1 URL submission, 0 victim clicks)

The application provides /submit ("Report a recipe"), where any user can paste
a URL. The submission is queued for the Master Baker bot, which then visits
that URL while authenticated as `admin`. That is the only delivery primitive
needed — there is no further interaction by the admin.

# End-to-end reproduction

  Step 1 — Register an attacker account
    Browse to /register, create user `alubhai` with any password, log in.

  Step 2 — Host the payload above on any attacker-controlled origin
    The PoC was hosted on a Python http.server tunnelled through serveo.net,
    and also confirmed working when hosted on GitHub Pages. Any origin works,
    because the server performs no Origin/Referer check.

  Step 3 — Submit the URL to the Master Baker
    Browse to /submit, paste the attacker URL, click "Send to the Master
    Baker". The application responds: "Sent — the Master Baker will check
    it shortly."

  Step 4 — The admin bot loads the page
    The bot is authenticated as `admin`. On page load, the inline <script>
    submits the hidden form to POST /share with `username=alubhai`. The
    browser attaches the bot's session cookie (SameSite=None permits this on
    a cross-site top-level POST). The server responds 302 → /vault and the
    admin's vault is now shared with `alubhai`.

  Step 5 — Read the admin vault
    Log back in as `alubhai`, navigate to /vault. The "Shared with you"
    section now contains an entry for the admin's box. Open it; the URL
    pattern is:

       https://leakyjar.intigriti.io/vault/f09ac8fe-e51a-4fbb-afa6-f9bfb77f937a

    The page lists all of the Master Baker's recipes:
       • House Sugar Cookies
       • Brown Butter Base
       • Master Baker's Secret Recipe   →  INTIGRITI{019ef404-1e44-7748-bdcf-ca7b12dbfee0}

# Independent verification of the share mechanic

Before exploiting against the bot, the share primitive was verified locally
between two attacker-owned accounts:

  • Account A ("redalu") added a recipe   name="Test", notes="MY_TEST_FLAG_123"
  • Account A submitted POST /share with username=alubhai
  • Account B ("alubhai") opened /vault   → "Shared with you" listed redalu
  • Opening redalu's box showed "Test — MY_TEST_FLAG_123" in full plaintext

This confirms that a successful /share grants the recipient unrestricted
read access to every recipe (name + notes) in the sharer's box, including
fields the application labels as "secret tips". When the sharer is `admin`,
the recipient — the attacker — reads the secret recipe containing the flag.

# Bonus finding: the same CSRF class also affects POST /vault/add

POST /vault/add takes (name, password) — the "password" field is the recipe
notes — and has the same lack of protection. The screenshot in this report
shows two "ATTACKER CONTROLLED RECIPE / This was injected without admin
consent" rows inside the Master Baker's vault. Those rows were planted by
chaining a second CSRF form against /vault/add during the same admin-bot
visit. While not required to read the flag, this demonstrates that the
weakness is integrity-impacting in addition to confidentiality-impacting: an
attacker can both read and silently write the victim's private recipe box.

# Why this passes the challenge rules

  • Leverages a vulnerability on the challenge page (CSRF on /share).
  • Not self-XSS — the exploit fires in the admin bot's authenticated
    session, not the attacker's.
  • Not a MiTM attack — works over normal HTTPS with no network position.
  • Works in the latest Chrome — confirmed against Chrome 149 stable.
  • Zero clicks from the victim once the URL is queued via /submit; the
    bot only has to load the page.
```

---

## 💥 Impact — *paste into the Impact field*

```
# Direct impact (demonstrated)

A completely unauthenticated outside attacker — needing only the ability to
register a normal Leaky Jar account, which is free and self-service — can
cause any logged-in baker to silently and irrevocably grant the attacker
read access to that baker's entire private recipe box, simply by getting the
victim to load a single attacker-controlled URL.

For the Master Baker (the application's admin user), this means full
disclosure of the recipe explicitly labelled "Master Baker's Secret Recipe",
which contains the challenge flag:

    INTIGRITI{019ef404-1e44-7748-bdcf-ca7b12dbfee0}

The product copy on /bakers describes the Master Baker as the "keeper of the
jar's most guarded recipes" who "shares the secret ones with no one." This
vulnerability inverts that guarantee: the attacker is now in the share list.

# Why the bar to exploitation is essentially zero

  • No authentication required to mount the attack (only to receive the
    leaked vault — and registration is open).
  • No special network position; works from any origin on the public
    internet because Origin and Referer are not validated.
  • No social engineering more elaborate than the challenge's own /submit
    feature, which is designed to send links to the Master Baker.
  • One HTML file is the entire payload; no scripting infrastructure, no
    second-stage server, no race condition or timing.
  • Works against the latest stable Chrome with default settings; no flags,
    no extensions, no downgrade.

# Privacy impact

"Private collection" is the product promise of /vault ("Your private
collection. Keep your recipes here, and share the box with bakers you
trust."). The vulnerability lets an attacker insert themselves into the
"bakers you trust" set without the victim's awareness or consent. Any data
the victim placed in the box — recipes, notes, secret tips, and, by design,
the Master Baker's flag-bearing secret recipe — is exposed.

# Integrity impact (bonus finding)

The same class of CSRF affects POST /vault/add, allowing an attacker not
only to read the victim's box but to write arbitrary recipes into it
(demonstrated by the "ATTACKER CONTROLLED RECIPE" rows that appear inside
the Master Baker's vault in the PoC screenshot). This means an attacker
can also tamper with what victims — including admin — believe to be their
own private notes. In a real-world deployment of an application of this
shape (note-taking, password vault, "private notes" SaaS), that is a path
to social-engineering follow-ons against the same victim.

# Scope of users affected

Every authenticated user of leakyjar.intigriti.io. The attack does not
target the admin specifically; the admin is simply the most valuable victim
because /submit makes them effectively a one-call delivery primitive. Any
baker who can be convinced to load a URL — via a recipe comment link, a
direct message, an email, or any external channel — is exposed identically.
```

---

## 🔧 Recommended solution — *paste into the Recommended solution field*

```
The root cause is the combination of (a) a state-changing POST endpoint
with no anti-CSRF defence and (b) a session cookie that is explicitly opted
into cross-site delivery via SameSite=None. Either of those two changes
alone closes this specific attack; both together is the recommended
defence-in-depth posture.

# Primary fix — add a CSRF token to /share (and every other state-changing endpoint)

Adopt a synchronizer token pattern:

  • On each authenticated GET that renders a form, embed a per-session
    (or per-request) random token in a hidden <input>:

        <input type="hidden" name="_csrf" value="{{ csrf_token() }}">

  • On every state-changing POST (/share, /vault/add, /submit, /register,
    /login, /logout), reject the request unless the submitted token matches
    the one bound to the session. Use a constant-time comparison.

  • In Flask specifically, Flask-WTF's CSRFProtect (or the equivalent
    flask-seasurf) plus {{ form.csrf_token }} in every template is a one-
    line change that fixes /share, /vault/add, and any future state-
    changing endpoint at once.

# Secondary fix — change the session cookie SameSite attribute

The session cookie is currently set with SameSite=None; Secure. Unless
the application genuinely needs to be embedded in third-party iframes or
called from third-party origins, change it to:

    Set-Cookie: session=...; Secure; HttpOnly; SameSite=Lax

SameSite=Lax keeps the cookie on safe top-level navigations (so direct
links from email etc. still log the user in) but withholds it from cross-
site form POSTs, which is exactly the channel this exploit relies on. If
no cross-site GET-initiated flows are needed either, SameSite=Strict is
even stronger.

In Flask this is a single config line:

    app.config["SESSION_COOKIE_SAMESITE"] = "Lax"
    app.config["SESSION_COOKIE_SECURE"]   = True
    app.config["SESSION_COOKIE_HTTPONLY"] = True

# Hardening (defence in depth)

  • Validate the Origin header on all state-changing POSTs. Reject the
    request if Origin is present and is not equal to the application's
    own origin. (Origin is sent by Chrome on every cross-site POST and
    cannot be forged from a normal browser context, so this is a cheap
    second line of defence that does not regress UX.)

  • If the application has any cookies that *must* be SameSite=None for
    a legitimate reason, split them: keep the session cookie SameSite=Lax,
    and use a separate cookie for the third-party feature.

  • Apply the same CSRF protection to /vault/add, /submit, /register,
    /login, and /logout. The PoC shows /vault/add is currently exploitable
    in the same way as /share.

  • Consider rendering the share-recipient field as an explicit confirm
    step ("You are about to share your entire recipe box with `alubhai`.
    Confirm?") for an extra round of in-browser UX friction. This is not
    a security control by itself, but it would have surfaced the silent
    share to the victim user.

# Verification after the fix

After deployment, the following request should be rejected (e.g. 400 or
403), not redirected to /vault with a 302:

    curl -i -X POST https://leakyjar.intigriti.io/share \
         -b "session=<valid_session>" \
         -d "username=anything" \
         -H "Origin: https://evil.com" \
         -H "Referer: https://evil.com/"

And in DevTools → Application → Cookies, the `session` cookie's SameSite
column should read "Lax" (or "Strict"), not "None".
```

---

## 📎 Suggested attachments

If the form allows attachments, attach the following to make the report stand out for the "best writeup" prize:

1. **`vault-shared-with-admin.png`** — your screenshot of the `redalu`'s recipe box visible to `alubhai`, proving the share primitive grants full read access (the local verification step).
2. **`admin-vault-flag.png`** — your screenshot of `admin`'s recipe box at `/vault/f09ac8fe-…` showing the `Master Baker's Secret Recipe` row with the flag, plus the two injected `ATTACKER CONTROLLED RECIPE` rows that demonstrate the bonus `/vault/add` CSRF.
3. **`exploit.html`** — the single-file payload, as a standalone artefact:

   ```html
   <!DOCTYPE html>
   <html>
     <body>
       <h1>Loading cookie recipe...</h1>
       <form id="x" action="https://leakyjar.intigriti.io/share" method="POST">
         <input type="hidden" name="username" value="alubhai">
       </form>
       <script>document.getElementById('x').submit();</script>
     </body>
   </html>
   ```

4. *(Optional)* A 30-second screen recording showing: submitting the URL via `/submit` → waiting → reloading `/vault` → opening the admin's shared box → flag visible.

---

## ✅ Pre-submit checklist

- [ ] Title pasted
- [ ] Asset set to `https://leakyjar.intigriti.io` (Tier 2)
- [ ] Endpoint set to `POST https://leakyjar.intigriti.io/share`
- [ ] Type = **CWE-352 Cross-Site Request Forgery (Other)**
- [ ] CVSS 4.0 selectors set as listed above (AV:N / AC:L / AT:N / PR:N / UI:P / VC:H / VI:H / VA:N / SC:N / SI:N / SA:N)
- [ ] PoC text pasted
- [ ] Impact text pasted
- [ ] Recommended solution text pasted
- [ ] IP populated via "Fetch my IP"
- [ ] Flag included in PoC: `INTIGRITI{019ef404-1e44-7748-bdcf-ca7b12dbfee0}`
- [ ] Screenshots attached
- [ ] Submitted before **29/06/2026 23:59 UTC**

Good luck — go grab that swag. 🏆🍪
