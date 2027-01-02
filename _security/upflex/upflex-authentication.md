---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Upflex Authentication
name_suffix: Authentication
oauth_flows: []
overview: Upflex declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Upflex
provider_slug: upflex
scheme_count: 2
schemes:
- description: 'The Open API page states: "The API uses SAML SSO, role-based access, and predictable booking endpoints to fit cleanly into enterprise architecture."'
  name: saml-sso
  source: https://www.upflex.com/open-api
  type: saml
- description: 'For SCIM provisioning "Upflex will generate and provide: A SCIM API URL" and "A Credential Header for authentication", shared securely with the customer IT team. Header name not published.'
  in: header
  name: scim-credential-header
  source: https://help.upflex.com/en/articles/11177109-upflex-scim-integration-guide
  type: apiKey
slug: upflex-authentication
source_filename: upflex-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "name: Upflex authentication\ngenerated: '2026-12-24'\nmethod: searched\nsource: https://www.upflex.com/open-api\ndocs: https://www.upflex.com/open-api\nnote: No public OpenAPI or API reference exists; the Open API is partner-gated. What follows is only what the provider's pages state.\nschemes:\n- name: saml-sso\n  type: saml\n  description: 'The Open API page states: \"The API uses SAML SSO, role-based access, and predictable booking endpoints to fit cleanly into enterprise architecture.\"'\n  source: https://www.upflex.com/open-api\n- name: scim-credential-header\n  type: apiKey\n  in: header\n  description: 'For SCIM provisioning \"Upflex will generate and provide: A SCIM API URL\" and \"A Credential Header for authentication\", shared securely with the customer IT team. Header name not published.'\n  source: https://help.upflex.com/en/articles/11177109-upflex-scim-integration-guide\nend_user_sso:\n  description: Corporate SSO login redirects to the company identity provider\
  \ \"(e.g., Okta, Azure AD, Google Workspace)\".\n  source: https://help.upflex.com/en/articles/11165947-corporate-sso\n"
source_yaml_url: https://artifacts.apis.io/upflex/authentication/upflex-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Flexible Workspace
- Co-Working
- Hybrid Work
- Desk Booking
- Workplace Management
- Corporate Real Estate
---
