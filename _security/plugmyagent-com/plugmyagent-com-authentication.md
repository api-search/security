---
anonymous_access: false
api_key_in: []
auth_types:
- apiKey
description: Authentication methods for PlugMyAgent APIs
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: PlugMyAgent Authentication
name_suffix: Authentication
oauth_flows: []
overview: PlugMyAgent secures its APIs with apiKey across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: PlugMyAgent
provider_slug: plugmyagent-com
scheme_count: 1
schemes:
- evidence: curl -X POST "https://identitytoolkit.googleapis.com/v1/accounts:signUp?key=API_KEY" ...
  how_to_obtain: Create a free Firebase project, enable Authentication, and copy the API key from the project config.
  location: query
  name: API key
  type: apiKey
slug: plugmyagent-com-authentication
source_filename: plugmyagent-com-authentication.yml
source_heading: Authentication Profile
source_url: https://www.plugmyagent.com/apis/firebase-authentication/
source_yaml: "generated: '2026-12-30'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://www.plugmyagent.com/apis/firebase-authentication/\nsources:\n- https://www.plugmyagent.com/apis/firebase-authentication/\n- https://www.plugmyagent.com/guides/api-keys-explained/\n- https://www.plugmyagent.com/tools/api-key-checker/\n- https://www.plugmyagent.com/apis/token-factory/\ndescription: Authentication methods for PlugMyAgent APIs\nschemes:\n- type: apiKey\n  name: API key\n  evidence: curl -X POST \"https://identitytoolkit.googleapis.com/v1/accounts:signUp?key=API_KEY\" ...\n  location: query\n  how_to_obtain: Create a free Firebase project, enable Authentication, and copy the API key from the project config.\nnote: No OAuth2, http-basic, jwt, hmac, mtls, or other schemes are documented on the provided pages. 1 extracted row(s) were dropped because their\n  quote was not on the page.\ndocs: https://www.plugmyagent.com/apis/firebase-authentication/\n"
source_yaml_url: https://artifacts.apis.io/plugmyagent-com/authentication/plugmyagent-com-authentication.yml
summary_line: apiKey · 1 scheme
tags:
- AI
- Tools
- Catalog
- Free
- Community
---
