---
anonymous_access: true
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Rivia.ai Authentication
name_suffix: Authentication
oauth_flows: []
overview: Rivia.ai declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Rivia.ai
provider_slug: riviaai
scheme_count: 2
schemes:
- applies_to: POST /pm_users/unread_ids/count
  evidence: 'Docs, "PM unread ids (public API)": "Authentication: none" — the user is matched by workspace_name + email in the payload.'
  type: none
- applies_to: rivia npm module (Tours, Checklist, ProductManagement)
  description: Widgets are scoped by a workspace ID / workspace name and, for changelog feeds, a board token passed client-side; the docs describe these as identifiers, not secrets, and name no API key, bearer token or OAuth flow.
  type: workspace-identifier
slug: riviaai-authentication
source_filename: riviaai-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: searched\nsource: https://dashboard.rivia.ai/docs\nname: Rivia.ai authentication\ndocs: https://dashboard.rivia.ai/docs\nschemes:\n- type: none\n  applies_to: POST /pm_users/unread_ids/count\n  evidence: 'Docs, \"PM unread ids (public API)\": \"Authentication: none\" — the user is matched by workspace_name + email in the payload.'\n- type: workspace-identifier\n  applies_to: rivia npm module (Tours, Checklist, ProductManagement)\n  description: Widgets are scoped by a workspace ID / workspace name and, for changelog feeds, a board token passed client-side; the docs describe these as identifiers, not secrets, and name no API key, bearer token or OAuth flow.\nnote: Admin dashboard (dashboard.rivia.ai) sign-in is a product login, not a documented API credential.\n"
source_yaml_url: https://artifacts.apis.io/riviaai/authentication/riviaai-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Product Tours
- User Onboarding
- Interactive Demos
- Product Management
- Changelog
- Feedback
- Digital Adoption
- Software-as-a-Service
---
