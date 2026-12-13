---
anonymous_access: false
api_key_in: []
auth_types: []
description: Authentication schemes for Step CI
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Step CI Authentication
name_suffix: Authentication
oauth_flows: []
overview: Step CI declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Step CI
provider_slug: step-ci
scheme_count: 1
schemes:
- evidence: You can call an OAuth-protected endpoint by utilizing the OAuth auth type in a HTTP step yaml
  flows:
  - client_credentials
  how_to_obtain: client_id and client_secret are provided in the yaml configuration
  name: OAuth
  token_url: https://app.auth0.com/oauth/token
  type: oauth2
slug: step-ci-authentication
source_filename: step-ci-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.stepci.com/guides/oauth.html
source_yaml: "generated: '2026-12-11'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.stepci.com/guides/oauth.html\nsources:\n- https://docs.stepci.com/guides/oauth.html\n- https://docs.stepci.com/guides/getting-started.html\n- https://docs.stepci.com/guides/setup-teardown.html\ndescription: Authentication schemes for Step CI\nschemes:\n- type: oauth2\n  name: OAuth\n  evidence: You can call an OAuth-protected endpoint by utilizing the OAuth auth type in a HTTP step yaml\n  flows:\n  - client_credentials\n  token_url: https://app.auth0.com/oauth/token\n  how_to_obtain: client_id and client_secret are provided in the yaml configuration\ndocs: https://docs.stepci.com/guides/oauth.html\n"
source_yaml_url: https://artifacts.apis.io/step-ci/authentication/step-ci-authentication.yml
summary_line: 1 scheme
tags:
- API Testing
- Functional Testing
- Testing
- CI/CD
- Quality Assurance
- Automation
- Open Source
---
