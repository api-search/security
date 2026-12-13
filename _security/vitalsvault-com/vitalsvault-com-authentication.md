---
anonymous_access: false
api_key_in: []
api_specs:
- filename: vitalsvault-com-openapi-generated.yml
  format: yaml
  label: Vitals Vault API
  slug: vitalsvault-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vitalsvault-com/openapi/_ae-authored/vitalsvault-com-openapi-generated.yml
auth_types: []
description: Vitals Vault provides two API surfaces. The Educational Biomarker API requires no authentication. The Partner FHIR R4 API uses OAuth 2.0 authorization code flow with PKCE S256 and PAR.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Vitals Vault Authentication
name_suffix: Authentication
oauth_flows: []
overview: Vitals Vault declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Vitals Vault
provider_slug: vitalsvault-com
scheme_count: 1
schemes:
- authorize_url: https://www.vitalsvault.com/oauth/authorize
  evidence: A consenting member's FHIR Patient / Observation / DiagnosticReport → OAuth 2.0 authorization code + PKCE S256 + PAR on the partner rail.
  flows:
  - authorization_code
  header: Authorization
  how_to_obtain: Manual registration via the partner application (https://www.vitalsvault.com/partners); Vitals Vault provisions credentials after approval.
  location: header
  name: OAuth 2.0 Authorization Code with PKCE S256 + PAR
  scopes:
  - patient/Patient.rs
  - patient/Observation.rs
  - patient/DiagnosticReport.rs
  type: oauth2
slug: vitalsvault-com-authentication
source_filename: vitalsvault-com-authentication.yml
source_heading: Authentication Profile
source_url: https://www.vitalsvault.com/auth.md
source_yaml: "generated: '2026-11-28'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://www.vitalsvault.com/auth.md\nsources:\n- https://www.vitalsvault.com/auth.md\n- https://www.vitalsvault.com/getting-started.md\n- https://www.vitalsvault.com/developers/mcp\ndescription: Vitals Vault provides two API surfaces. The Educational Biomarker API requires no authentication. The Partner FHIR R4 API uses OAuth\n  2.0 authorization code flow with PKCE S256 and PAR.\nschemes:\n- type: oauth2\n  name: OAuth 2.0 Authorization Code with PKCE S256 + PAR\n  evidence: A consenting member's FHIR Patient / Observation / DiagnosticReport → OAuth 2.0 authorization code + PKCE S256 + PAR on the partner\n    rail.\n  location: header\n  header: Authorization\n  flows:\n  - authorization_code\n  authorize_url: https://www.vitalsvault.com/oauth/authorize\n  scopes:\n  - patient/Patient.rs\n  - patient/Observation.rs\n  - patient/DiagnosticReport.rs\n  how_to_obtain: Manual registration\
  \ via the partner application (https://www.vitalsvault.com/partners); Vitals Vault provisions credentials after\n    approval.\nnote: The Educational Biomarker API does not require any credential; calls are made without an Authorization header.\ndocs: https://www.vitalsvault.com/auth.md\n"
source_yaml_url: https://artifacts.apis.io/vitalsvault-com/authentication/vitalsvault-com-authentication.yml
summary_line: 1 scheme
tags:
- Health
- Lab Testing
- Biomarkers
- Personalized Medicine
- Company
---
