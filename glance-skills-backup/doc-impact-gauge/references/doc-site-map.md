# Doc Site Map — glancedocs.pages.dev

**Snapshot date:** 2026-07-01, taken from `https://glancedocs.pages.dev/llms.txt`.

**Important caveat:** `llms.txt` is not a link index — it's a raw content dump of full
page bodies for a subset of the developer docs, concatenated under `FILE: <path>` markers.
The paths below are everything that appeared in that dump on the snapshot date. This is
**known to be incomplete** relative to the live site — it does not include the Portal
end-user docs (SSO, Manage Group, Dashboard, general account/admin pages), which clearly
exist on glancedocs.pages.dev but weren't present in this particular `llms.txt` capture.

Use this file for a fast first pass. If a ticket doesn't match anything here but plausibly
touches customer-facing behavior, don't conclude "no page exists" — say so explicitly and,
when possible, fetch the live `llms.txt` (or check the site directly) before ruling it out.

## Cobrowse (`/developer/glance-cobrowse/...`) — 7 pages

Keywords: Cobrowse, screen share, script tag, cross-domain, add button, attributes

- `/developer/glance-cobrowse` (overview)
- `/developer/glance-cobrowse/quickstart`
- `/developer/glance-cobrowse/script_tag`
- `/developer/glance-cobrowse/add_button`
- `/developer/glance-cobrowse/attributes`
- `/developer/glance-cobrowse/cross-domain`
- `/developer/glance-cobrowse/cross-domain/advanced`
- `/developer/glance-cobrowse/trouble` (troubleshooting)

## Agent Workspace Integrations (`/developer/integrations/agent_workspace/...`) — 9 pages

Keywords: agent workspace, CRM/CCaaS integration, and each vendor name below

- `/developer/integrations/agent_workspace` (overview)
- `/developer/integrations/agent_workspace/amazon` — Amazon Connect
- `/developer/integrations/agent_workspace/dynamics` — Microsoft Dynamics
- `/developer/integrations/agent_workspace/five9` — Five9
- `/developer/integrations/agent_workspace/genesys` — Genesys (overview)
- `/developer/integrations/agent_workspace/genesys/joining_sessions`
- `/developer/integrations/agent_workspace/genesys/manual_install`
- `/developer/integrations/agent_workspace/genesys/reporting`
- `/developer/integrations/agent_workspace/genesys/roles_auth`
- `/developer/integrations/agent_workspace/twilio_flex` — Twilio Flex

## Login Key (`/developer/integrations/login-key/...`) — 6 pages

Keywords: Login Key, SSO for integrations, HMAC, auth token, login check

- `/developer/integrations/login-key` (overview)
- `/developer/integrations/login-key/integration_loginkey`
- `/developer/integrations/login-key/integration_samples`
- `/developer/integrations/login-key/integration_security`
- `/developer/integrations/login-key/integration_usage`
- `/developer/integrations/login-key/login_check`

## Misc / index pages

- `/developer` (developer docs home)
- `/developer/integrations` (integrations index)
- `/api` — references the OpenAPI spec at `/v1.json`
- `/404`

## Known gaps (not in this snapshot, but likely exist on the live site)

- Portal end-user documentation: Single Sign-On / SSO configuration, Manage Group,
  Dashboard, general account/admin settings
- Anything versioned separately from the developer docs (e.g. release-specific portal
  help content)

If a ticket touches one of these known-gap areas, don't report "no existing page" as if
that settles the matter — say the snapshot doesn't cover that area and it's worth checking
the live site or asking the docs team whether a page already exists elsewhere.
