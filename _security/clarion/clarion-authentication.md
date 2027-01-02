---
anonymous_access: false
api_key_in: []
api_specs:
- filename: clarion-call-api-openapi.yml
  format: yaml
  label: Clarion Call API
  slug: clarion-call-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clarion/openapi/clarion-call-api-openapi.yml
- filename: clarion-eligibility-api-openapi.yml
  format: yaml
  label: Clarion Eligibility API
  slug: clarion-eligibility-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clarion/openapi/clarion-eligibility-api-openapi.yml
- filename: clarion-health-api-openapi.yml
  format: yaml
  label: Clarion Health API
  slug: clarion-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clarion/openapi/clarion-health-api-openapi.yml
- filename: clarion-patient-api-openapi.yml
  format: yaml
  label: Clarion Patient API
  slug: clarion-patient-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clarion/openapi/clarion-patient-api-openapi.yml
- filename: clarion-phone-number-api-openapi.yml
  format: yaml
  label: Clarion Phone Number API
  slug: clarion-phone-number-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clarion/openapi/clarion-phone-number-api-openapi.yml
- filename: clarion-sequence-manager-api-openapi.yml
  format: yaml
  label: Clarion Sequence Manager API
  slug: clarion-sequence-manager-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clarion/openapi/clarion-sequence-manager-api-openapi.yml
- filename: clarion-tool-api-openapi.yml
  format: yaml
  label: Clarion Tool API
  slug: clarion-tool-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clarion/openapi/clarion-tool-api-openapi.yml
- filename: clarion-workflow-api-openapi.yml
  format: yaml
  label: Clarion Workflow API
  slug: clarion-workflow-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clarion/openapi/clarion-workflow-api-openapi.yml
auth_types: []
description: Most requests require you to set your authentication token in the `Authorization` header. You can do this by adding an `Authorization` header and setting the value to `Bearer <your_auth_token>`.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Clarion Authentication
name_suffix: Authentication
oauth_flows: []
overview: Clarion declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Clarion
provider_slug: clarion
scheme_count: 1
schemes:
- evidence: Most requests require you to set your authentication token in the `Authorization` header. You can do this by adding an `Authorization` header and setting the value to `Bearer <your_auth_token>`.
  header: Authorization
  how_to_obtain: During your onboarding process, you should have received your developer API key via secure sharing.
  location: header
  name: Bearer
  type: http-bearer
slug: clarion-authentication
source_filename: clarion-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.clarionhealth.com/api-reference/introduction.md
source_yaml: "generated: '2026-12-14'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.clarionhealth.com/api-reference/introduction.md\nsources:\n- https://docs.clarionhealth.com/api-reference/introduction.md\ndescription: Most requests require you to set your authentication token in the `Authorization` header. You can do this by adding an `Authorization`\n  header and setting the value to `Bearer <your_auth_token>`.\nschemes:\n- type: http-bearer\n  name: Bearer\n  evidence: Most requests require you to set your authentication token in the `Authorization` header. You can do this by adding an `Authorization`\n    header and setting the value to `Bearer <your_auth_token>`.\n  location: header\n  header: Authorization\n  how_to_obtain: During your onboarding process, you should have received your developer API key via secure sharing.\ndocs: https://docs.clarionhealth.com/api-reference/introduction.md\n"
source_yaml_url: https://artifacts.apis.io/clarion/authentication/clarion-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Artificial Intelligence
- Healthcare
- Automation
- Front Office
---
