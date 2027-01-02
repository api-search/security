---
anonymous_access: false
api_key_in: []
api_specs:
- filename: entitybind-com-openapi-generated.yml
  format: yaml
  label: EntityBind AML Onboard API
  slug: entitybind-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/entitybind-com/openapi/_ae-authored/entitybind-com-openapi-generated.yml
auth_types: []
description: Entity Bind uses API keys supplied as a Bearer token in the Authorization header.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: EntityBind AML Onboard Authentication
name_suffix: Authentication
oauth_flows: []
overview: EntityBind AML Onboard declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: EntityBind AML Onboard
provider_slug: entitybind-com
scheme_count: 1
schemes:
- evidence: "curl --fail --silent --show-error https://app.entitybind.com/v1/credential \n  -H \"Authorization: Bearer $ENTITYBIND_API_KEY\""
  header: Authorization
  location: header
  name: Bearer
  type: http-bearer
slug: entitybind-com-authentication
source_filename: entitybind-com-authentication.yml
source_heading: Authentication Profile
source_url: https://entitybind.com/llms/signup.txt
source_yaml: "generated: '2026-12-28'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://entitybind.com/llms/signup.txt\nsources:\n- https://entitybind.com/llms/signup.txt\n- https://entitybind.com/waitlist\n- https://entitybind.com/use-cases/kyc-and-onboarding\n- https://entitybind.com/api/quickstart.txt\ndescription: Entity Bind uses API keys supplied as a Bearer token in the Authorization header.\nschemes:\n- type: http-bearer\n  name: Bearer\n  evidence: \"curl --fail --silent --show-error https://app.entitybind.com/v1/credential \\n  -H \\\"Authorization: Bearer $ENTITYBIND_API_KEY\\\"\"\n  location: header\n  header: Authorization\ndocs: https://entitybind.com/llms/signup.txt\n"
source_yaml_url: https://artifacts.apis.io/entitybind-com/authentication/entitybind-com-authentication.yml
summary_line: 1 scheme
tags:
- Entity Resolution
- API
- MCP
- Data Quality
- Identity
---
