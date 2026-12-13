---
anonymous_access: false
api_key_in: []
api_specs:
- filename: hopdrive-openapi-generated.yml
  format: yaml
  label: HopDrive API
  slug: hopdrive-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hopdrive/openapi/_ae-authored/hopdrive-openapi-generated.yml
auth_types: []
description: Authentication uses a short‑lived token obtained by posting client credentials to an authorize endpoint.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: HopDrive Authentication
name_suffix: Authentication
oauth_flows: []
overview: HopDrive declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: HopDrive
provider_slug: hopdrive
scheme_count: 1
schemes:
- evidence: An authentication token may be retrieved by posting a valid client_id and client_secret to the /authorize endpoint.
  how_to_obtain: Email the HopDrive Tech Team to receive a client_id and client_secret for your customer account.
  name: client_credentials
  token_url: https://api.hopdrive.com/v1/authorize
  type: other
slug: hopdrive-authentication
source_filename: hopdrive-authentication.yml
source_heading: Authentication Profile
source_url: https://api.hopdrive.com/docs/authentication/
source_yaml: "generated: '2026-12-04'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://api.hopdrive.com/docs/authentication/\nsources:\n- https://api.hopdrive.com/docs/authentication/\n- https://api.hopdrive.com/docs/\ndescription: Authentication uses a short‑lived token obtained by posting client credentials to an authorize endpoint.\nschemes:\n- type: other\n  name: client_credentials\n  evidence: An authentication token may be retrieved by posting a valid client_id and client_secret to the /authorize endpoint.\n  token_url: https://api.hopdrive.com/v1/authorize\n  how_to_obtain: Email the HopDrive Tech Team to receive a client_id and client_secret for your customer account.\ndocs: https://api.hopdrive.com/docs/authentication/\n"
source_yaml_url: https://artifacts.apis.io/hopdrive/authentication/hopdrive-authentication.yml
summary_line: 1 scheme
tags:
- Automotive
- Mobility
- Logistics
- Software Platform
---
