---
anonymous_access: false
api_key_in: []
api_specs:
- filename: goformz-files-api-openapi.yml
  format: yaml
  label: GoFormz Files API
  slug: goformz-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/goformz/openapi/goformz-files-api-openapi.yml
- filename: goformz-formz-api-openapi.yml
  format: yaml
  label: GoFormz Formz API
  slug: goformz-formz-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/goformz/openapi/goformz-formz-api-openapi.yml
- filename: goformz-groups-api-openapi.yml
  format: yaml
  label: GoFormz Groups API
  slug: goformz-groups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/goformz/openapi/goformz-groups-api-openapi.yml
- filename: goformz-queue-api-openapi.yml
  format: yaml
  label: GoFormz Queue API
  slug: goformz-queue-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/goformz/openapi/goformz-queue-api-openapi.yml
- filename: goformz-templates-api-openapi.yml
  format: yaml
  label: GoFormz Templates API
  slug: goformz-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/goformz/openapi/goformz-templates-api-openapi.yml
- filename: goformz-users-api-openapi.yml
  format: yaml
  label: GoFormz Users API
  slug: goformz-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/goformz/openapi/goformz-users-api-openapi.yml
- filename: goformz-webhooks-api-openapi.yml
  format: yaml
  label: GoFormz Webhooks API
  slug: goformz-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/goformz/openapi/goformz-webhooks-api-openapi.yml
- filename: goformz-data-sources-api-openapi.yml
  format: yaml
  label: GoFormz Data Sources API
  slug: goformz-data-sources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/goformz/openapi/goformz-data-sources-api-openapi.yml
auth_types: []
description: Authentication methods for GoFormz API
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: GoFormz Authentication
name_suffix: Authentication
oauth_flows: []
overview: GoFormz declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: GoFormz
provider_slug: goformz
scheme_count: 1
schemes:
- evidence: Authentication to the API occurs via HTTP Basic Authentication. To authenticate your request, add an Authorization header to the list of request headers where "username:password" is encoded as a Base64 string.
  how_to_obtain: Encode "username:password" as Base64 and include it in the Authorization header as "Basic <Base64 string>".
  name: Basic Authorization (Deprecated)
  type: http-basic
slug: goformz-authentication
source_filename: goformz-authentication.yml
source_heading: Authentication Profile
source_url: https://developers.goformz.com/reference/authentication
source_yaml: "generated: '2026-12-02'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://developers.goformz.com/reference/authentication\nsources:\n- https://developers.goformz.com/reference/authentication\n- https://help.goformz.com/en/articles/2542163-setting-up-a-custom-email-connection-smtp-oauth-2-0\n- https://help.goformz.com/en/articles/13241014-multi-factor-authentication\n- https://developers.goformz.com/reference/getting-started\ndescription: Authentication methods for GoFormz API\nschemes:\n- type: http-basic\n  name: Basic Authorization (Deprecated)\n  evidence: Authentication to the API occurs via HTTP Basic Authentication. To authenticate your request, add an Authorization header to the list\n    of request headers where \"username:password\" is encoded as a Base64 string.\n  how_to_obtain: Encode \"username:password\" as Base64 and include it in the Authorization header as \"Basic <Base64 string>\".\ndocs: https://developers.goformz.com/reference/authentication\n\
  note: 1 extracted row(s) were dropped because their quote was not on the page.\n"
source_yaml_url: https://artifacts.apis.io/goformz/authentication/goformz-authentication.yml
summary_line: 1 scheme
tags:
- Mobile Forms
- Field Data
- Enterprise Software
- Automation
- Compliance
---
