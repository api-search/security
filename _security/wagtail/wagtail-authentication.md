---
anonymous_access: false
api_key_in: []
api_specs:
- filename: wagtail-openapi-generated.yml
  format: yaml
  label: Wagtail CMS API
  slug: wagtail-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wagtail/openapi/_ae-authored/wagtail-openapi-generated.yml
auth_types: []
description: Authentication for the Wagtail v3 API uses bearer tokens.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Wagtail CMS Authentication
name_suffix: Authentication
oauth_flows: []
overview: Wagtail CMS declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Wagtail CMS
provider_slug: wagtail
scheme_count: 1
schemes:
- evidence: 'Send the token in the Authorization header of every request:'
  header: Authorization
  how_to_obtain: Create tokens in the admin under Settings → API tokens or via the command line with ./manage.py api_tokens create.
  location: header
  name: Bearer token
  type: http-bearer
slug: wagtail-authentication
source_filename: wagtail-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.wagtail.org/en/stable/advanced_topics/api/v3/authentication.html
source_yaml: "generated: '2026-12-19'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.wagtail.org/en/stable/advanced_topics/api/v3/authentication.html\nsources:\n- https://docs.wagtail.org/en/stable/advanced_topics/api/v3/authentication.html\n- https://docs.wagtail.org/en/latest/advanced_topics/api/v3/authentication.html\n- https://docs.wagtail.org/en/stable/getting_started/index.html\n- https://docs.wagtail.org/en/stable/getting_started/tutorial.html\ndescription: Authentication for the Wagtail v3 API uses bearer tokens.\nschemes:\n- type: http-bearer\n  name: Bearer token\n  evidence: 'Send the token in the Authorization header of every request:'\n  location: header\n  header: Authorization\n  how_to_obtain: Create tokens in the admin under Settings → API tokens or via the command line with ./manage.py api_tokens create.\nnote: No OAuth2 or other authentication schemes are documented on the provided pages.\ndocs: https://docs.wagtail.org/en/stable/advanced_topics/api/v3/authentication.html\n"
source_yaml_url: https://artifacts.apis.io/wagtail/authentication/wagtail-authentication.yml
summary_line: 1 scheme
tags:
- CMS
- Content Management
- Django
- Python
- Headless CMS
- Open Source
- REST API
- Pages
- Image
- Documents
---
