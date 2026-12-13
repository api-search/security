---
anonymous_access: false
api_key_in: []
auth_types: []
description: Authentication for Aktoria Robotics agents uses bearer tokens contained in the robot-key.json file.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Aktoria Robotics Authentication
name_suffix: Authentication
oauth_flows: []
overview: Aktoria Robotics declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Aktoria Robotics
provider_slug: aktoria-robotics
scheme_count: 1
schemes:
- evidence: It holds bearer tokens and your signed license.
  header: Authorization
  how_to_obtain: The bearer token is provided in the robot-key.json credential bundle obtained from the Aktoria integration page.
  location: header
  name: Bearer Token
  type: http-bearer
slug: aktoria-robotics-authentication
source_filename: aktoria-robotics-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.aktoria.com/quickstart/
source_yaml: "generated: '2026-12-08'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.aktoria.com/quickstart/\nsources:\n- https://docs.aktoria.com/quickstart/\ndescription: Authentication for Aktoria Robotics agents uses bearer tokens contained in the robot-key.json file.\nschemes:\n- type: http-bearer\n  name: Bearer Token\n  evidence: It holds bearer tokens and your signed license.\n  location: header\n  header: Authorization\n  how_to_obtain: The bearer token is provided in the robot-key.json credential bundle obtained from the Aktoria integration page.\nnote: No other authentication schemes (apiKey, oauth2, http-basic, jwt, hmac, mtls, other) are described on the page.\ndocs: https://docs.aktoria.com/quickstart/\n"
source_yaml_url: https://artifacts.apis.io/aktoria-robotics/authentication/aktoria-robotics-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Robotics
- Teleoperation
- Robot Fleet Management
- Data Collection
- Remote Operation
- Y Combinator
- Artificial Intelligence
---
