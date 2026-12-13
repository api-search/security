---
anonymous_access: false
api_key_in: []
auth_types: []
description: 'Travel Code uses password‑less authentication: a magic link sent to the user''s email or a device passkey.'
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Travel Code Authentication
name_suffix: Authentication
oauth_flows: []
overview: Travel Code declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Travel Code
provider_slug: travel-code-com
scheme_count: 2
schemes:
- evidence: You sign in to Travel Code without a password, using a link sent to your email or a passkey on your device.
  how_to_obtain: Enter your email on the sign‑in page, click Continue, and a sign‑in link is emailed to you. Click the link within 15 minutes to be signed in.
  name: Email Magic Link
  type: other
- evidence: A passkey lets you sign in with one touch — using your fingerprint, Face ID, or device PIN. No email and no code needed.
  how_to_obtain: Set up a passkey via Profile → Passkeys → Set up passkey, then use the "Sign in with a passkey" option on the sign‑in page.
  name: Passkey
  type: other
slug: travel-code-com-authentication
source_filename: travel-code-com-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.travel-code.com/hc/travel-chat/articles/1776530111-managing-your-account-login-issues-and-account-deletion
source_yaml: "generated: '2026-11-27'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.travel-code.com/hc/travel-chat/articles/1776530111-managing-your-account-login-issues-and-account-deletion\nsources:\n- https://docs.travel-code.com/hc/travel-chat/articles/1776530111-managing-your-account-login-issues-and-account-deletion\n- https://docs.travel-code.com/hc/travel-chat/articles/feature-login-email-link-en-signing-in-with-an-email-link-magic-link\n- https://docs.travel-code.com/hc/travel-chat/articles/feature-login-passkey-en-signing-in-with-a-passkey-one-touch-access\n- https://docs.travel-code.com/hc/travel-chat/articles/feature-account-sessions-admin-en-managing-employees-sessions-and-signing-people-out\ndescription: 'Travel Code uses password‑less authentication: a magic link sent to the user''s email or a device passkey.'\nschemes:\n- type: other\n  name: Email Magic Link\n  evidence: You sign in to Travel Code without a password, using a link sent\
  \ to your email or a passkey on your device.\n  how_to_obtain: Enter your email on the sign‑in page, click Continue, and a sign‑in link is emailed to you. Click the link within 15 minutes\n    to be signed in.\n- type: other\n  name: Passkey\n  evidence: A passkey lets you sign in with one touch — using your fingerprint, Face ID, or device PIN. No email and no code needed.\n  how_to_obtain: Set up a passkey via Profile → Passkeys → Set up passkey, then use the \"Sign in with a passkey\" option on the sign‑in page.\ndocs: https://docs.travel-code.com/hc/travel-chat/articles/1776530111-managing-your-account-login-issues-and-account-deletion\n"
source_yaml_url: https://artifacts.apis.io/travel-code-com/authentication/travel-code-com-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Travel
- Booking
- Management
---
