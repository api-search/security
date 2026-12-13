---
anonymous_access: false
api_key_in: []
api_specs:
- filename: shopsavvy-com-api-openapi.json
  format: json
  label: ShopSavvy Data API API
  slug: shopsavvy-data-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shopsavvy-com/openapi/_original/shopsavvy-com-api-openapi.json
auth_types: []
description: Authentication methods for ShopSavvy Data API
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Monolith Technologies, Inc. Authentication
name_suffix: Authentication
oauth_flows: []
overview: Monolith Technologies, Inc. declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Monolith Technologies, Inc.
provider_slug: shopsavvy-com
scheme_count: 2
schemes:
- evidence: Include your API key in the `Authorization` header as a Bearer token, or as an `api_key` query parameter.
  header: Authorization
  how_to_obtain: Create and manage API keys in the Data API Dashboard under API Keys after subscribing to a plan.
  location: header
  name: Bearer token
  type: http-bearer
- evidence: Include your API key in the `Authorization` header as a Bearer token, or as an `api_key` query parameter.
  how_to_obtain: Create and manage API keys in the Data API Dashboard under API Keys after subscribing to a plan.
  location: query
  name: api_key query parameter
  type: apiKey
slug: shopsavvy-com-authentication
source_filename: shopsavvy-com-authentication.yml
source_heading: Authentication Profile
source_url: https://shopsavvy.com/data/documentation/authentication.md
source_yaml: "generated: '2026-11-22'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://shopsavvy.com/data/documentation/authentication.md\nsources:\n- https://shopsavvy.com/data/documentation/authentication.md\n- https://shopsavvy.com/data/documentation/quickstart.md\ndescription: Authentication methods for ShopSavvy Data API\nschemes:\n- type: http-bearer\n  name: Bearer token\n  evidence: Include your API key in the `Authorization` header as a Bearer token, or as an `api_key` query parameter.\n  location: header\n  header: Authorization\n  how_to_obtain: Create and manage API keys in the Data API Dashboard under API Keys after subscribing to a plan.\n- type: apiKey\n  name: api_key query parameter\n  evidence: Include your API key in the `Authorization` header as a Bearer token, or as an `api_key` query parameter.\n  location: query\n  how_to_obtain: Create and manage API keys in the Data API Dashboard under API Keys after subscribing to a plan.\ndocs: https://shopsavvy.com/data/documentation/authentication.md\n"
source_yaml_url: https://artifacts.apis.io/shopsavvy-com/authentication/shopsavvy-com-authentication.yml
summary_line: 2 schemes
tags:
- Company
---
