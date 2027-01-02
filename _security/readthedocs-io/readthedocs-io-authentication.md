---
anonymous_access: false
api_key_in: []
api_specs:
- filename: readthedocs-io-openapi-generated.yml
  format: yaml
  label: Read the Docs API
  slug: readthedocs-io-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/readthedocs-io/openapi/_ae-authored/readthedocs-io-openapi-generated.yml
auth_types: []
description: Authentication methods described in the Read the Docs documentation.
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Read the Docs Authentication
name_suffix: Authentication
oauth_flows: []
overview: Read the Docs declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Read the Docs
provider_slug: readthedocs-io
scheme_count: 2
schemes:
- evidence: You can create an account on Read the Docs using your email address and a password.
  name: Email and password
  type: http-basic
- evidence: Token authentication is required to use the generic endpoint, you will find this token on the integration details page. The token should be passed in as a request parameter, either as form data or as part of JSON data input.
  header: token
  how_to_obtain: Found on the project’s Integrations dashboard page (Settings ‣ Integrations).
  location: query
  name: Generic API integration token
  type: apiKey
slug: readthedocs-io-authentication
source_filename: readthedocs-io-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.readthedocs.com/platform/stable/intro/accounts.html
source_yaml: "generated: '2026-12-24'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.readthedocs.com/platform/stable/intro/accounts.html\nsources:\n- https://docs.readthedocs.com/platform/stable/intro/accounts.html\n- https://docs.readthedocs.com/platform/stable/guides/management/2fa.html\n- https://docs.readthedocs.com/platform/stable/guides/setup/index.html\n- https://docs.readthedocs.com/platform/stable/guides/setup/git-repo-manual.html\ndescription: Authentication methods described in the Read the Docs documentation.\nschemes:\n- type: http-basic\n  name: Email and password\n  evidence: You can create an account on Read the Docs using your email address and a password.\n- type: apiKey\n  name: Generic API integration token\n  evidence: Token authentication is required to use the generic endpoint, you will find this token on the integration details page. The token\n    should be passed in as a request parameter, either as form data or as part of\
  \ JSON data input.\n  location: query\n  header: token\n  how_to_obtain: Found on the project’s Integrations dashboard page (Settings ‣ Integrations).\ndocs: https://docs.readthedocs.com/platform/stable/intro/accounts.html\n"
source_yaml_url: https://artifacts.apis.io/readthedocs-io/authentication/readthedocs-io-authentication.yml
summary_line: 2 schemes
tags:
- Documentation Hosting
- Developer Tools
- CDN
- Private Documentation
- Team Management
- Open Source Support
---
