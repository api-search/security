---
anonymous_access: false
api_key_in: []
api_specs:
- filename: phano-ai-openapi-generated.yml
  format: yaml
  label: Phano API
  slug: phano-ai-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phano-ai/openapi/_ae-authored/phano-ai-openapi-generated.yml
auth_types: []
description: Authentication methods described on Phano login and signup pages.
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: Phano Authentication
name_suffix: Authentication
oauth_flows: []
overview: Phano declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: Phano
provider_slug: phano-ai
scheme_count: 3
schemes:
- evidence: Se connecter avec Google
  name: Google
  type: oauth2
- evidence: Se connecter avec Microsoft
  name: Microsoft
  type: oauth2
- evidence: 'Email

    Mot de passe'
  name: EmailPassword
  type: http-basic
slug: phano-ai-authentication
source_filename: phano-ai-authentication.yml
source_heading: Authentication Profile
source_url: https://phano.ai/auth/login
source_yaml: "generated: '2026-11-20'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://phano.ai/auth/login\nsources:\n- https://phano.ai/auth/login\n- https://phano.ai/auth/signup\n- https://phano.ai/customer-success/onboarding-client-saas\n- https://phano.ai/glossaire/onboarding\ndescription: Authentication methods described on Phano login and signup pages.\nschemes:\n- type: oauth2\n  name: Google\n  evidence: Se connecter avec Google\n- type: oauth2\n  name: Microsoft\n  evidence: Se connecter avec Microsoft\n- type: http-basic\n  name: EmailPassword\n  evidence: 'Email\n\n    Mot de passe'\ndocs: https://phano.ai/auth/login\n"
source_yaml_url: https://artifacts.apis.io/phano-ai/authentication/phano-ai-authentication.yml
summary_line: 3 schemes
tags:
- Company
- Artificial Intelligence
- Customer Success
- Software-as-a-Service
- CRM
---
