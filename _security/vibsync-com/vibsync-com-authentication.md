---
anonymous_access: false
api_key_in: []
auth_types: []
description: 'Vibsync supports two authentication methods: OAuth browser sign‑in (no token) and machine‑token bearer authentication.'
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: VibSync Authentication
name_suffix: Authentication
oauth_flows: []
overview: VibSync declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: VibSync
provider_slug: vibsync-com
scheme_count: 1
schemes:
- evidence: From the selected team's “Connect agent” action, confirm the team and issue a machine token (shown only once — keep it secret and out of git).
  header: Authorization
  how_to_obtain: Issue a machine token from the team’s Connect agent page; the token is provided once and stored in an environment variable (e.g., VIBSYNC_TOKEN).
  location: header
  name: machine token
  type: http-bearer
slug: vibsync-com-authentication
source_filename: vibsync-com-authentication.yml
source_heading: Authentication Profile
source_url: https://vibsync.com/getting-started
source_yaml: "generated: '2026-11-28'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://vibsync.com/getting-started\nsources:\n- https://vibsync.com/getting-started\n- https://vibsync.com/ja/getting-started\ndescription: 'Vibsync supports two authentication methods: OAuth browser sign‑in (no token) and machine‑token bearer authentication.'\nschemes:\n- type: http-bearer\n  name: machine token\n  evidence: From the selected team's “Connect agent” action, confirm the team and issue a machine token (shown only once — keep it secret and\n    out of git).\n  location: header\n  header: Authorization\n  how_to_obtain: Issue a machine token from the team’s Connect agent page; the token is provided once and stored in an environment variable (e.g.,\n    VIBSYNC_TOKEN).\ndocs: https://vibsync.com/getting-started\nnote: 1 extracted row(s) were dropped because their quote was not on the page.\n"
source_yaml_url: https://artifacts.apis.io/vibsync-com/authentication/vibsync-com-authentication.yml
summary_line: 1 scheme
tags:
- Collaboration
- Cloud Storage
- Real-time Sync
- Security
---
