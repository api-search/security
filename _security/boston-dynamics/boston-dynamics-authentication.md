---
anonymous_access: false
api_key_in: []
api_specs:
- filename: boston-dynamics-openapi-generated.yml
  format: yaml
  label: Boston Dynamics API
  slug: boston-dynamics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/boston-dynamics/openapi/_ae-authored/boston-dynamics-openapi-generated.yml
auth_types: []
description: Authentication for Spot robots is performed via the AuthClient which accepts a username and password and returns a user token.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Boston Dynamics Authentication
name_suffix: Authentication
oauth_flows: []
overview: Boston Dynamics declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Boston Dynamics
provider_slug: boston-dynamics
scheme_count: 1
schemes:
- evidence: Authenticate to the robot with a username/password combo.
  how_to_obtain: Call AuthClient.auth(username, password) to receive a user token string.
  name: AuthClient username/password
  type: other
slug: boston-dynamics-authentication
source_filename: boston-dynamics-authentication.yml
source_heading: Authentication Profile
source_url: https://dev.bostondynamics.com/python/bosdyn-client/src/bosdyn/client/auth
source_yaml: "generated: '2026-12-23'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://dev.bostondynamics.com/python/bosdyn-client/src/bosdyn/client/auth\nsources:\n- https://dev.bostondynamics.com/python/bosdyn-client/src/bosdyn/client/auth\n- https://dev.bostondynamics.com/python/bosdyn-client/src/bosdyn/client/token_cache\n- https://dev.bostondynamics.com/python/bosdyn-client/src/bosdyn/client/token_manager\n- https://dev.bostondynamics.com/docs/concepts/choreography/choreographer_setup\ndescription: Authentication for Spot robots is performed via the AuthClient which accepts a username and password and returns a user token.\nschemes:\n- type: other\n  name: AuthClient username/password\n  evidence: Authenticate to the robot with a username/password combo.\n  how_to_obtain: Call AuthClient.auth(username, password) to receive a user token string.\nnote: The documentation does not describe standard HTTP authentication schemes (apiKey, oauth2, http-bearer,\
  \ http-basic, jwt, hmac, mtls).\ndocs: https://dev.bostondynamics.com/python/bosdyn-client/src/bosdyn/client/auth\n"
source_yaml_url: https://artifacts.apis.io/boston-dynamics/authentication/boston-dynamics-authentication.yml
summary_line: 1 scheme
tags:
- Atlas
- Boston Dynamics
- Fleet Management
- gRPC
- Hardware
- Humanoid Robots
- Industrial Inspection
- Quadrupedal Robots
- Robotics
- Spot
- Stretch
- Warehouse Automation
---
