---
anonymous_access: true
api_key_in: []
auth_types:
- apiKey
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: 511WI Authentication
name_suffix: Authentication
oauth_flows: []
overview: 511WI secures its APIs with apiKey across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: 511WI
provider_slug: 511wi-gov
scheme_count: 2
schemes:
- applies_to: 511WI API (https://511wi.gov/api/v2/get/*, https://511wi.gov/api/v3/get/winterroads)
  description: Requires a developer key. For most calls, query string 'key' parameter is required.
  evidence: https://511wi.gov/help/endpoint/cameras
  in: query
  name: DeveloperKey
  onboarding: A registered account is needed before you can sign up for a Developer API key.
  parameter: key
  signup: https://511wi.gov/my511/register
  type: apiKey
- applies_to: https://511wi.gov/api/wzdx, https://511wi.gov/api/TPIMS_Dynamic, https://511wi.gov/api/TPIMS_Static
  description: Probed 2026-12-30 with an anonymous GET; each returned HTTP 200 JSON without a key.
  name: Open feeds
  type: none
slug: 511wi-gov-authentication
source_filename: 511wi-gov-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-30'\nmethod: searched\nsource: https://511wi.gov/developers/doc\ndocs: https://511wi.gov/developers/doc\nsummary: The 511WI REST API requires a developer key passed in the 'key' query string parameter. A registered 511WI account is needed before a Developer API key can be requested, and the key is shown on the developer documentation page once logged in. The WZDx and TPIMS feeds linked from the same page answer without a key.\nschemes:\n  - name: DeveloperKey\n    type: apiKey\n    in: query\n    parameter: key\n    description: \"Requires a developer key. For most calls, query string 'key' parameter is required.\"\n    applies_to: 511WI API (https://511wi.gov/api/v2/get/*, https://511wi.gov/api/v3/get/winterroads)\n    onboarding: \"A registered account is needed before you can sign up for a Developer API key.\"\n    signup: https://511wi.gov/my511/register\n    evidence: https://511wi.gov/help/endpoint/cameras\n  - name: Open feeds\n    type: none\n  \
  \  applies_to: https://511wi.gov/api/wzdx, https://511wi.gov/api/TPIMS_Dynamic, https://511wi.gov/api/TPIMS_Static\n    description: Probed 2026-12-30 with an anonymous GET; each returned HTTP 200 JSON without a key.\n"
source_yaml_url: https://artifacts.apis.io/511wi-gov/authentication/511wi-gov-authentication.yml
summary_line: apiKey · 2 schemes
tags:
- Company
- Government
- Transportation
- Traffic
- Travel Information
- Wisconsin
- Cameras
- Road Conditions
- Work Zones
- Truck Parking
---
