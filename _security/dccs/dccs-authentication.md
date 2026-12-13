---
anonymous_access: false
api_key_in: []
auth_types: []
description: Authentication schemes used by SMRT Systems APIs
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: DCCS Authentication
name_suffix: Authentication
oauth_flows: []
overview: DCCS declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: DCCS
provider_slug: dccs
scheme_count: 1
schemes:
- evidence: 'Authorization: `Basic ${btoa(settings.apiKey + '':'')}`'
  header: Authorization
  location: header
  name: Basic
  type: http-basic
slug: dccs-authentication
source_filename: dccs-authentication.yml
source_heading: Authentication Profile
source_url: https://support.smrtsystems.com/en/articles/17666157-how-to-get-an-api-key.md
source_yaml: "generated: '2026-11-29'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://support.smrtsystems.com/en/articles/17666157-how-to-get-an-api-key.md\nsources:\n- https://support.smrtsystems.com/en/articles/17666157-how-to-get-an-api-key.md\n- https://support.smrtsystems.com/en/articles/9011367-birdeye-segment-setup.md\n- https://support.smrtsystems.com/en/articles/9011376-how-to-setup-a-locker-group.md\n- https://support.smrtsystems.com/en/articles/9011377-how-to-setup-a-subscription.md\ndescription: Authentication schemes used by SMRT Systems APIs\nschemes:\n- type: http-basic\n  name: Basic\n  evidence: 'Authorization: `Basic ${btoa(settings.apiKey + '':'')}`'\n  location: header\n  header: Authorization\ndocs: https://support.smrtsystems.com/en/articles/17666157-how-to-get-an-api-key.md\n"
source_yaml_url: https://artifacts.apis.io/dccs/authentication/dccs-authentication.yml
summary_line: 1 scheme
tags:
- Company
---
