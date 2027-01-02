---
anonymous_access: false
api_key_in: []
api_specs:
- filename: zingtree-openapi-generated.yml
  format: yaml
  label: Zingtree REST API
  slug: zingtree-rest-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zingtree/openapi/_ae-authored/zingtree-openapi-generated.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Zingtree Authentication
name_suffix: Authentication
oauth_flows: []
overview: Zingtree declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Zingtree
provider_slug: zingtree
scheme_count: 1
schemes:
- credential_location: If needed, your API Key can be found from My Account > Organizations and Billing > API & Data.
  description: Requests to the API require an X-Api-Key header with your Organization’s API key
  header: X-Api-Key
  in: header
  issued_to: Account admins only (the API key is visible to account admins only)
  name: apiKey
  scope: organization
  type: apiKey
slug: zingtree-authentication
source_filename: zingtree-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-02'\nmethod: searched\nsource: https://help.zingtree.com/hc/en-us/articles/5048766502043-Zingtree-API\ndocs: https://help.zingtree.com/hc/en-us/articles/5048766502043-Zingtree-API\nschemes:\n- name: apiKey\n  type: apiKey\n  in: header\n  header: X-Api-Key\n  description: \"Requests to the API require an X-Api-Key header with your Organization’s API key\"\n  credential_location: \"If needed, your API Key can be found from My Account > Organizations and Billing > API & Data.\"\n  scope: organization\n  issued_to: Account admins only (the API key is visible to account admins only)\noauth2: false\nnote: The REST API documents a single organization-wide API key and no OAuth scopes. The PHP wrapper sends the same X-Api-Key header. The help center has a SharePoint OAuth setup guide, but it covers an outbound CX Actions connection, not auth for Zingtree's own API.\n"
source_yaml_url: https://artifacts.apis.io/zingtree/authentication/zingtree-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Decision Trees
- Workflow Automation
- Contact Center
- Customer Service
- Agent Guidance
- No-Code
---
