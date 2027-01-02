---
anonymous_access: false
api_key_in: []
auth_types: []
description: Authentication for Zenlayer requires a username/password plus a Time‑based One‑time Password (TOTP) from an authenticator app.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Zenlayer Authentication
name_suffix: Authentication
oauth_flows: []
overview: Zenlayer declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Zenlayer
provider_slug: zenlayer
scheme_count: 1
schemes:
- evidence: You must type a valid verification code from your authenticator app during sign-in.
  how_to_obtain: User generates a TOTP code with a supported authenticator app (e.g., Authy, Duo Mobile, Microsoft Authenticator, Google Authenticator) and enters it during sign‑in.
  name: Multi‑factor Authentication (TOTP)
  type: other
slug: zenlayer-authentication
source_filename: zenlayer-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.console.zenlayer.com/welcome/platform/account-management/multi-factor-authentication.md
source_yaml: "generated: '2026-12-25'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.console.zenlayer.com/welcome/platform/account-management/multi-factor-authentication.md\nsources:\n- https://docs.console.zenlayer.com/welcome/platform/account-management/multi-factor-authentication.md\n- https://docs.console.zenlayer.com/welcome/bare-metal/get-started/create-a-bare-metal-instance/set-login-credentials.md\n- https://docs.console.zenlayer.com/welcome/elastic-compute/networking/byoip/05-onboarding-lifecycle.md\ndescription: Authentication for Zenlayer requires a username/password plus a Time‑based One‑time Password (TOTP) from an authenticator app.\nschemes:\n- type: other\n  name: Multi‑factor Authentication (TOTP)\n  evidence: You must type a valid verification code from your authenticator app during sign-in.\n  how_to_obtain: User generates a TOTP code with a supported authenticator app (e.g., Authy, Duo Mobile, Microsoft Authenticator, Google Authenticator)\n\
  \    and enters it during sign‑in.\ndocs: https://docs.console.zenlayer.com/welcome/platform/account-management/multi-factor-authentication.md\n"
source_yaml_url: https://artifacts.apis.io/zenlayer/authentication/zenlayer-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Cloud
- Edge Computing
- Artificial Intelligence
- Distributed Network
---
