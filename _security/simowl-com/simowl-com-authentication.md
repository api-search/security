---
anonymous_access: false
api_key_in: []
api_specs:
- filename: simowl-com-v1-openapi.json
  format: json
  label: SimOwl travel eSIM API V1 API
  slug: simowl-travel-esim-api-v1-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/simowl-com/openapi/_original/simowl-com-v1-openapi.json
auth_types: []
description: SimOwl provides a REST API that authenticates requests using a Bearer token.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: SimOwl Authentication
name_suffix: Authentication
oauth_flows: []
overview: SimOwl declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: SimOwl
provider_slug: simowl-com
scheme_count: 1
schemes:
- evidence: Everything in the dashboard is available as a REST API with a Bearer key, so you can sell eSIMs from your website, POS, CRM or app.
  header: Authorization
  how_to_obtain: Obtain the Bearer token from the SimOwl partner dashboard after account approval.
  location: header
  name: Bearer key
  type: http-bearer
slug: simowl-com-authentication
source_filename: simowl-com-authentication.yml
source_heading: Authentication Profile
source_url: https://simowl.com/esim-wholesale
source_yaml: "generated: '2026-12-21'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://simowl.com/esim-wholesale\nsources:\n- https://simowl.com/esim-wholesale\n- https://simowl.com/guides/esim-umrah\ndescription: SimOwl provides a REST API that authenticates requests using a Bearer token.\nschemes:\n- type: http-bearer\n  name: Bearer key\n  evidence: Everything in the dashboard is available as a REST API with a Bearer key, so you can sell eSIMs from your website, POS, CRM or app.\n  location: header\n  header: Authorization\n  how_to_obtain: Obtain the Bearer token from the SimOwl partner dashboard after account approval.\nnote: No other authentication schemes (apiKey, oauth2, http-basic, etc.) are mentioned on the provided pages.\ndocs: https://simowl.com/esim-wholesale\n"
source_yaml_url: https://artifacts.apis.io/simowl-com/authentication/simowl-com-authentication.yml
summary_line: 1 scheme
tags:
- Travel
- eSIM
- Prepaid
- Mobile Data
---
