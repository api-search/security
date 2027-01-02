---
anonymous_access: false
api_key_in: []
auth_types: []
description: Authentication schemes for RapidSpike API
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Rapidspike Authentication
name_suffix: Authentication
oauth_flows: []
overview: Rapidspike declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Rapidspike
provider_slug: rapidspike
scheme_count: 1
schemes:
- evidence: The API achieves authentication programmatically by generating a signature using your account’s public key and the current UTC Unix timestamp. Ir then signs it using SHA1 encryption with your private key.
  how_to_obtain: Obtain via Account > API Keys in RapidSpike portal.
  location: query
  name: RapidSpike API Key
  type: apiKey
slug: rapidspike-authentication
source_filename: rapidspike-authentication.yml
source_heading: Authentication Profile
source_url: https://support.rapidspike.com/article/api-authentication/
source_yaml: "generated: '2026-12-20'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://support.rapidspike.com/article/api-authentication/\nsources:\n- https://support.rapidspike.com/article/api-authentication/\n- https://support.rapidspike.com/support-category/getting-started/\ndescription: Authentication schemes for RapidSpike API\nschemes:\n- type: apiKey\n  name: RapidSpike API Key\n  evidence: The API achieves authentication programmatically by generating a signature using your account’s public key and the current UTC Unix\n    timestamp. Ir then signs it using SHA1 encryption with your private key.\n  location: query\n  how_to_obtain: Obtain via Account > API Keys in RapidSpike portal.\ndocs: https://support.rapidspike.com/article/api-authentication/\n"
source_yaml_url: https://artifacts.apis.io/rapidspike/authentication/rapidspike-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Security
- Monitoring
- Penetration Testing
- Performance
---
