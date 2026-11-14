# clearsightreports.com

Client reporting portal for ERS, DRS, and Welcomemat verticals.
Hosted on Netlify. Auth via Netlify Identity.

---

## Structure

```
index.html                          Root login page
ers/[client-slug]/index.html        ERS client shell pages
drs/[client-slug]/index.html        DRS client shell pages
welcomemat/[client-slug]/index.html Welcomemat client shell pages
netlify.toml                        Netlify config + redirects
```

---

## Netlify Setup (one-time)

1. Create a new site in Netlify, connect this GitHub repo
2. Set custom domain: clearsightreports.com
3. Enable Netlify Identity: Site settings > Identity > Enable
4. Set registration to "Invite only"
5. Enable Email templates (optional but recommended)
6. Under Identity > Settings > External providers -- leave off unless needed

---

## Role Naming Convention

Roles are set per user in Netlify Identity > Users > Edit user > Roles.

| Role | Access |
|------|--------|
| `admin` | All reports |
| `ers-[client-slug]` | That ERS client's report only |
| `drs-[client-slug]` | That DRS client's report only |
| `welcomemat-[client-slug]` | That Welcomemat client's report only |

Example: a Jump Around contact gets role `ers-jump-around-party-rentals`.

---

## Adding a New Client

1. Create a new folder: `ers/[client-slug]/`
2. Copy `ers/jump-around-party-rentals/index.html` into it
3. Update these three values in the new file:
   - `REPORT_URL` - the Claude artifact URL for that client
   - `REPORT_PERIOD` - current month label shown in the header
   - `portal-client` span text - client display name
   - `allowedRoles` array - add the client-specific role
4. Commit and push - Netlify deploys automatically
5. In Netlify Identity, invite the client's contact email
6. Set their role to `ers-[client-slug]`

---

## Updating a Report (Monthly)

The report itself is a Claude artifact. When the artifact is updated with new monthly data:
1. Update `REPORT_PERIOD` in the client's `index.html` to the new month
2. If the artifact URL changed, update `REPORT_URL`
3. Commit and push

The iframe pulls the artifact live -- no other changes needed.

---

## Never

- Do not host NSYGHT clients here (those go on reports.nsyght.com)
- Do not surface the Fullsteam Marketing name in any client-facing page
- Do not add public registration -- invite only
