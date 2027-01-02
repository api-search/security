---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Dreeze Authentication
name_suffix: Authentication
oauth_flows: []
overview: Dreeze declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Dreeze
provider_slug: dreeze
scheme_count: 2
schemes:
- access_evidence: Administrators decide whether assistant access is off, read-only, or read-write for the organization, and which members may use it.
  access_levels:
  - false
  - read-only
  - read-write
  evidence: Users sign in with their own Dreeze account, so every request carries their identity and is limited by their role, and there are no API keys to issue or rotate.
  name: dreeze-mcp-user-sign-in
  surface: Dreeze MCP (hosted)
  type: user-sign-in
- evidence: Integrate with your IAM/IDaaS provider using SAML 2.0
  name: saml-sso
  surface: Dreeze console sign-in
  type: saml2
slug: dreeze-authentication
source_filename: dreeze-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-15'\nmethod: searched\nsource: https://www.dreeze.com/whitepapers/how-dreeze-recovers-cloud-applications/\ndocs: https://www.dreeze.com/whitepapers/how-dreeze-recovers-cloud-applications/\nsummary: No OpenAPI or API reference is published, so the REST API's authentication scheme is undocumented. The whitepaper documents only the hosted MCP server's model - users sign in with their own Dreeze account (no API keys), requests carry the user's identity and role, and admins set assistant access to off, read-only or read-write. User sign-in to the product integrates with IAM/IDaaS providers via SAML 2.0.\nschemes:\n- name: dreeze-mcp-user-sign-in\n  type: user-sign-in\n  surface: Dreeze MCP (hosted)\n  evidence: \"Users sign in with their own Dreeze account, so every request carries their identity and is limited by their role, and there are no API keys to issue or rotate.\"\n  access_levels: [off, read-only, read-write]\n  access_evidence: \"Administrators decide\
  \ whether assistant access is off, read-only, or read-write for the organization, and which members may use it.\"\n- name: saml-sso\n  type: saml2\n  surface: Dreeze console sign-in\n  evidence: \"Integrate with your IAM/IDaaS provider using SAML 2.0\"\n"
source_yaml_url: https://artifacts.apis.io/dreeze/authentication/dreeze-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Cloud Backup
- Disaster Recovery
- Cyber Recovery
- Amazon Web Services
- Microsoft Azure
- Cloud Infrastructure
- Data Protection
---
