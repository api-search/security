---
anonymous_access: false
api_key_in: []
api_specs:
- filename: verne-robotics-openapi-generated.yml
  format: yaml
  label: Verne Finetune API
  slug: verne-finetune-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/verne-robotics/openapi/_ae-authored/verne-robotics-openapi-generated.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Verne Robotics Authentication
name_suffix: Authentication
oauth_flows: []
overview: Verne Robotics declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Verne Robotics
provider_slug: verne-robotics
scheme_count: 1
schemes:
- description: Send the key in the Authorization header of each request.
  format: API key (prefix vsk_)
  header: Authorization
  in: header
  issuance: Open your Profile page and select Create key. Give the key a name and select its access. Copy the key. The app shows it one time.
  key_prefix: vsk_
  lifecycle:
  - A key does not expire. Revoke a key that you do not use.
  - A revoked key stops immediately.
  - A key stops when the member who made it leaves your organization.
  name: bearer
  ownership: A key belongs to your organization. It reads and writes the data of your organization only.
  restrictions:
  - A key cannot make or revoke keys, and it cannot change a profile.
  - An API key cannot pay, read the balance or change the billing settings. Only a member who signs in can.
  scheme: bearer
  scopes:
  - finetune:read
  - finetune:write
  storage: Verne stores only a hash of the key and cannot show it again.
  type: http
slug: verne-robotics-authentication
source_filename: verne-robotics-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://docs.vernerobotics.com/api\ndocs: https://docs.vernerobotics.com/api\nname: Verne Robotics authentication\nschemes:\n- name: bearer\n  type: http\n  scheme: bearer\n  in: header\n  header: Authorization\n  format: API key (prefix vsk_)\n  description: Send the key in the Authorization header of each request.\n  key_prefix: vsk_\n  issuance: Open your Profile page and select Create key. Give the key a name and select its access. Copy the key. The app shows it one time.\n  scopes:\n  - finetune:read\n  - finetune:write\n  lifecycle:\n  - A key does not expire. Revoke a key that you do not use.\n  - A revoked key stops immediately.\n  - A key stops when the member who made it leaves your organization.\n  ownership: A key belongs to your organization. It reads and writes the data of your organization only.\n  restrictions:\n  - A key cannot make or revoke keys, and it cannot change a profile.\n  - An API key cannot pay,\
  \ read the balance or change the billing settings. Only a member who signs in can.\n  storage: Verne stores only a hash of the key and cannot show it again.\nuser_sign_in: Sign in with the Google account of your work email (app.vernerobotics.com); API access is by organization API key.\nprerequisites:\n- A member of your organization must accept the Verne Model Services Agreement in the app before a key can upload data or start a finetune.\npresigned_urls: 'Upload and checkpoint download URLs carry their own credential: do not send the key to them; they expire after 15 minutes.'\n"
source_yaml_url: https://artifacts.apis.io/verne-robotics/authentication/verne-robotics-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Robotics
- Physical AI
- Machine Learning
- Model Fine-Tuning
- Foundation Models
- Industrial Automation
---
