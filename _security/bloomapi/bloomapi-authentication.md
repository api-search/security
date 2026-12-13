---
anonymous_access: false
api_key_in: []
api_specs:
- filename: bloomapi-audit-events-api-openapi.yml
  format: yaml
  label: BloomAPI Audit events API
  slug: bloomapi-audit-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bloomapi/openapi/bloomapi-audit-events-api-openapi.yml
- filename: bloomapi-campaigns-api-openapi.yml
  format: yaml
  label: BloomAPI Campaigns API
  slug: bloomapi-campaigns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bloomapi/openapi/bloomapi-campaigns-api-openapi.yml
- filename: bloomapi-conversations-api-openapi.yml
  format: yaml
  label: BloomAPI Conversations API
  slug: bloomapi-conversations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bloomapi/openapi/bloomapi-conversations-api-openapi.yml
- filename: bloomapi-member-events-api-openapi.yml
  format: yaml
  label: BloomAPI Member events API
  slug: bloomapi-member-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bloomapi/openapi/bloomapi-member-events-api-openapi.yml
- filename: bloomapi-members-api-openapi.yml
  format: yaml
  label: BloomAPI Members API
  slug: bloomapi-members-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bloomapi/openapi/bloomapi-members-api-openapi.yml
- filename: bloomapi-messages-api-openapi.yml
  format: yaml
  label: BloomAPI Messages API
  slug: bloomapi-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bloomapi/openapi/bloomapi-messages-api-openapi.yml
- filename: bloomapi-organization-api-openapi.yml
  format: yaml
  label: BloomAPI Organization API
  slug: bloomapi-organization-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bloomapi/openapi/bloomapi-organization-api-openapi.yml
- filename: bloomapi-participants-api-openapi.yml
  format: yaml
  label: BloomAPI Participants API
  slug: bloomapi-participants-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bloomapi/openapi/bloomapi-participants-api-openapi.yml
- filename: bloomapi-patient-conversations-api-openapi.yml
  format: yaml
  label: BloomAPI Patient conversations API
  slug: bloomapi-patient-conversations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bloomapi/openapi/bloomapi-patient-conversations-api-openapi.yml
- filename: bloomapi-patient-imports-api-openapi.yml
  format: yaml
  label: BloomAPI Patient imports API
  slug: bloomapi-patient-imports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bloomapi/openapi/bloomapi-patient-imports-api-openapi.yml
- filename: bloomapi-patient-messages-api-openapi.yml
  format: yaml
  label: BloomAPI Patient messages API
  slug: bloomapi-patient-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bloomapi/openapi/bloomapi-patient-messages-api-openapi.yml
- filename: bloomapi-patients-api-openapi.yml
  format: yaml
  label: BloomAPI Patients API
  slug: bloomapi-patients-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bloomapi/openapi/bloomapi-patients-api-openapi.yml
- filename: bloomapi-phone-numbers-api-openapi.yml
  format: yaml
  label: BloomAPI Phone numbers API
  slug: bloomapi-phone-numbers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bloomapi/openapi/bloomapi-phone-numbers-api-openapi.yml
- filename: bloomapi-profile-api-openapi.yml
  format: yaml
  label: BloomAPI Profile API
  slug: bloomapi-profile-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bloomapi/openapi/bloomapi-profile-api-openapi.yml
- filename: bloomapi-reactions-api-openapi.yml
  format: yaml
  label: BloomAPI Reactions API
  slug: bloomapi-reactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bloomapi/openapi/bloomapi-reactions-api-openapi.yml
- filename: bloomapi-teams-api-openapi.yml
  format: yaml
  label: BloomAPI Teams API
  slug: bloomapi-teams-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bloomapi/openapi/bloomapi-teams-api-openapi.yml
- filename: bloomapi-users-api-openapi.yml
  format: yaml
  label: BloomAPI Users API
  slug: bloomapi-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bloomapi/openapi/bloomapi-users-api-openapi.yml
- filename: bloomapi-workspaces-api-openapi.yml
  format: yaml
  label: BloomAPI Workspaces API
  slug: bloomapi-workspaces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bloomapi/openapi/bloomapi-workspaces-api-openapi.yml
auth_types: []
description: Authentication methods for BloomText API
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: BloomAPI Authentication
name_suffix: Authentication
oauth_flows: []
overview: BloomAPI declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: BloomAPI
provider_slug: bloomapi
scheme_count: 1
schemes:
- evidence: 'Every request carries an API key as a Bearer token: Header Authorization : Bearer <API key>'
  header: Authorization
  how_to_obtain: An Owner or IT person creates a key in Settings → Organizations → your organization → Developers and copies the full key the first time it is shown.
  location: header
  name: API key
  type: http-bearer
slug: bloomapi-authentication
source_filename: bloomapi-authentication.yml
source_heading: Authentication Profile
source_url: https://www.bloomtext.com/how-to/admin/api-keys.md
source_yaml: "generated: '2026-12-11'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://www.bloomtext.com/how-to/admin/api-keys.md\nsources:\n- https://www.bloomtext.com/how-to/admin/api-keys.md\n- https://www.bloomtext.com/developers/api/authentication/index.html\n- https://www.bloomtext.com/developers/api/api-keys/index.html\n- https://www.bloomtext.com/developers/api/oauth-quickstart/index.html\ndescription: Authentication methods for BloomText API\nschemes:\n- type: http-bearer\n  name: API key\n  evidence: 'Every request carries an API key as a Bearer token: Header Authorization : Bearer <API key>'\n  location: header\n  header: Authorization\n  how_to_obtain: An Owner or IT person creates a key in Settings → Organizations → your organization → Developers and copies the full key the\n    first time it is shown.\ndocs: https://www.bloomtext.com/how-to/admin/api-keys.md\nnote: 1 extracted row(s) were dropped because their quote was not on the page.\n"
source_yaml_url: https://artifacts.apis.io/bloomapi/authentication/bloomapi-authentication.yml
summary_line: 1 scheme
tags:
- HIPAA Texting
- Patient Communication
- Healthcare Messaging
- Team Messaging
- Broadcast SMS
- Video Visits
- Patient API
---
