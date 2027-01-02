---
anonymous_access: false
api_key_in: []
api_specs:
- filename: codewall-ai-openapi-generated.yml
  format: yaml
  label: CodeWall API
  slug: codewall-ai-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/codewall-ai/openapi/_ae-authored/codewall-ai-openapi-generated.yml
auth_types: []
description: Authentication schemes supported by CodeWall for authenticated penetration testing.
kind: authentication
layout: security
mechanism_count: 7
method: searched
name: CodeWall Authentication
name_suffix: Authentication
oauth_flows: []
overview: CodeWall declares 7 security scheme(s) across its OpenAPI definitions.
provider_name: CodeWall
provider_slug: codewall-ai
scheme_count: 7
schemes:
- evidence: 'CodeWall sends it as Authorization: Bearer <token> with every request'
  header: Authorization
  how_to_obtain: Enter the token value in the Bearer Token credential type.
  location: header
  name: Bearer token
  type: http-bearer
- evidence: 'CodeWall encodes and sends it as a standard Authorization: Basic header'
  header: Authorization
  how_to_obtain: Enter the username and password in the Basic Auth credential type.
  location: header
  name: Basic auth
  type: http-basic
- evidence: CodeWall includes all custom headers with every request
  header: custom (user‑defined, e.g., X-API-Key)
  how_to_obtain: 'Add one or more key‑value pairs (e.g., X-API-Key: your-key) in the Custom Headers credential type.'
  location: header
  name: Custom headers
  type: apiKey
- evidence: The agent then uses those cookies to test as a logged‑in user.
  how_to_obtain: Capture an authenticated browser session using the CodeWall extension, which reads session cookies.
  location: cookie
  name: Browser session
  type: other
- evidence: Create the credential on the Settings → Credentials page (see Reusable credentials below), choosing TOTP Authenticator
  how_to_obtain: Enter the account's setup key (base32 secret) when creating a TOTP Authenticator credential.
  location: header
  name: Authenticator app (TOTP)
  type: other
- evidence: CodeWall needs to read the inbox of the test login account to retrieve the code.
  how_to_obtain: Create an Email OTP credential with the test account's username and password.
  location: header
  name: Email one-time code (OTP)
  type: other
- evidence: CodeWall retrieves the link from the test mailbox and opens it once, in the same browser session, to complete login.
  how_to_obtain: Create an Email Magic Link credential with the test account's username and password.
  location: header
  name: Email magic link
  type: other
slug: codewall-ai-authentication
source_filename: codewall-ai-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.codewall.ai/how-to/define-authentication
source_yaml: "generated: '2026-12-22'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.codewall.ai/how-to/define-authentication\nsources:\n- https://docs.codewall.ai/how-to/define-authentication\n- https://docs.codewall.ai/settings/authentication\n- https://docs.codewall.ai/reference/authentication-methods\n- https://docs.codewall.ai/api-reference/authentication\ndescription: Authentication schemes supported by CodeWall for authenticated penetration testing.\nschemes:\n- type: http-bearer\n  name: Bearer token\n  evidence: 'CodeWall sends it as Authorization: Bearer <token> with every request'\n  location: header\n  header: Authorization\n  how_to_obtain: Enter the token value in the Bearer Token credential type.\n- type: http-basic\n  name: Basic auth\n  evidence: 'CodeWall encodes and sends it as a standard Authorization: Basic header'\n  location: header\n  header: Authorization\n  how_to_obtain: Enter the username and password in the Basic Auth credential\
  \ type.\n- type: apiKey\n  name: Custom headers\n  evidence: CodeWall includes all custom headers with every request\n  location: header\n  header: custom (user‑defined, e.g., X-API-Key)\n  how_to_obtain: 'Add one or more key‑value pairs (e.g., X-API-Key: your-key) in the Custom Headers credential type.'\n- type: other\n  name: Browser session\n  evidence: The agent then uses those cookies to test as a logged‑in user.\n  location: cookie\n  how_to_obtain: Capture an authenticated browser session using the CodeWall extension, which reads session cookies.\n- type: other\n  name: Authenticator app (TOTP)\n  evidence: Create the credential on the Settings → Credentials page (see Reusable credentials below), choosing TOTP Authenticator\n  location: header\n  how_to_obtain: Enter the account's setup key (base32 secret) when creating a TOTP Authenticator credential.\n- type: other\n  name: Email one-time code (OTP)\n  evidence: CodeWall needs to read the inbox of the test login account to retrieve\
  \ the code.\n  location: header\n  how_to_obtain: Create an Email OTP credential with the test account's username and password.\n- type: other\n  name: Email magic link\n  evidence: CodeWall retrieves the link from the test mailbox and opens it once, in the same browser session, to complete login.\n  location: header\n  how_to_obtain: Create an Email Magic Link credential with the test account's username and password.\ndocs: https://docs.codewall.ai/how-to/define-authentication\n"
source_yaml_url: https://artifacts.apis.io/codewall-ai/authentication/codewall-ai-authentication.yml
summary_line: 7 schemes
tags:
- Company
- Security
- Penetration Testing
- Artificial Intelligence
- Continuous Integration
---
