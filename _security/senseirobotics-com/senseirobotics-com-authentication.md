---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Sensei Robotics Authentication
name_suffix: Authentication
oauth_flows: []
overview: Sensei Robotics declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Sensei Robotics
provider_slug: senseirobotics-com
scheme_count: 1
schemes:
- evidence: https://github.com/senseirobotics/sensei-cli/blob/main/sensei/api.py
  format: ApiKey <api key>
  header: Authorization
  in: header
  name: ApiKey
  type: apiKey
slug: senseirobotics-com-authentication
source_filename: senseirobotics-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "name: Sensei Robotics authentication\ngenerated: '2026-12-23'\nmethod: searched\nsource: https://github.com/senseirobotics/sensei-cli/blob/main/sensei/api.py\nnote: No public API documentation exists; the scheme is read from the provider's own open-source client (sensei-cli), which sends every request to https://api.senseirobotics.com/ with this header. Keys are issued to customers; no public signup flow for keys is published.\nschemes:\n- name: ApiKey\n  type: apiKey\n  in: header\n  header: Authorization\n  format: \"ApiKey <api key>\"\n  evidence: https://github.com/senseirobotics/sensei-cli/blob/main/sensei/api.py\n"
source_yaml_url: https://artifacts.apis.io/senseirobotics-com/authentication/senseirobotics-com-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Robotics
- Training Data
- Data Marketplace
- Machine Learning
- Datasets
- Y Combinator
---
