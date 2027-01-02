---
anonymous_access: false
api_key_in: []
auth_types:
- other
- http-bearer
description: Authentication methods described in Formgong documentation
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Formgong Authentication
name_suffix: Authentication
oauth_flows: []
overview: Formgong secures its APIs with other and http-bearer across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Formgong
provider_slug: formgong-com
scheme_count: 2
schemes:
- evidence: Nodemailer chose AUTH LOGIN (Gmail gets AUTH PLAIN)
  header: Authorization
  location: header
  name: SMTP basic authentication
  type: other
- evidence: 'the app has to log in with OAuth, which Nodemailer supports with type: "OAuth2"'
  header: Authorization
  location: header
  name: OAuth2 for SMTP
  type: http-bearer
slug: formgong-com-authentication
source_filename: formgong-com-authentication.yml
source_heading: Authentication Profile
source_url: https://formgong.com/en/blog/office-365-smtp-535-authentication-unsuccessful.md
source_yaml: "generated: '2026-12-29'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://formgong.com/en/blog/office-365-smtp-535-authentication-unsuccessful.md\nsources:\n- https://formgong.com/en/blog/office-365-smtp-535-authentication-unsuccessful.md\n- https://formgong.com/en/blog/nodemailer-missing-credentials-for-plain.md\n- https://formgong.com/en/blog/unexpected-token-doctype-is-not-valid-json.md\n- https://formgong.com/en/docs/store-connection/\ndescription: Authentication methods described in Formgong documentation\nschemes:\n- type: other\n  name: SMTP basic authentication\n  evidence: Nodemailer chose AUTH LOGIN (Gmail gets AUTH PLAIN)\n  location: header\n  header: Authorization\n- type: http-bearer\n  name: OAuth2 for SMTP\n  evidence: 'the app has to log in with OAuth, which Nodemailer supports with type: \"OAuth2\"'\n  location: header\n  header: Authorization\ndocs: https://formgong.com/en/blog/office-365-smtp-535-authentication-unsuccessful.md\n\
  note: 1 extracted row(s) were dropped because their quote was not on the page.\n"
source_yaml_url: https://artifacts.apis.io/formgong-com/authentication/formgong-com-authentication.yml
summary_line: other/http-bearer · 2 schemes
tags:
- Form Builder
- No Backend
- Telegram Integration
- Email Integration
- EU Data Jurisdiction
- Software-as-a-Service
---
