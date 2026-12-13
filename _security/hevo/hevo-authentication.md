---
anonymous_access: false
api_key_in: []
api_specs:
- filename: hevo-destinations-api-openapi.yml
  format: yaml
  label: Hevo Destinations API
  slug: hevo-destinations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hevo/openapi/hevo-destinations-api-openapi.yml
- filename: hevo-event-types-api-openapi.yml
  format: yaml
  label: Hevo Event Types API
  slug: hevo-event-types-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hevo/openapi/hevo-event-types-api-openapi.yml
- filename: hevo-metadata-api-openapi.yml
  format: yaml
  label: Hevo Metadata API
  slug: hevo-metadata-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hevo/openapi/hevo-metadata-api-openapi.yml
- filename: hevo-models-api-openapi.yml
  format: yaml
  label: Hevo Models API
  slug: hevo-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hevo/openapi/hevo-models-api-openapi.yml
- filename: hevo-oauth-accounts-api-openapi.yml
  format: yaml
  label: Hevo OAuth Accounts API
  slug: hevo-oauth-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hevo/openapi/hevo-oauth-accounts-api-openapi.yml
- filename: hevo-objects-api-openapi.yml
  format: yaml
  label: Hevo Objects API
  slug: hevo-objects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hevo/openapi/hevo-objects-api-openapi.yml
- filename: hevo-pipeline-jobs-api-openapi.yml
  format: yaml
  label: Hevo Pipeline Jobs API
  slug: hevo-pipeline-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hevo/openapi/hevo-pipeline-jobs-api-openapi.yml
- filename: hevo-pipeline-objects-api-openapi.yml
  format: yaml
  label: Hevo Pipeline Objects API
  slug: hevo-pipeline-objects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hevo/openapi/hevo-pipeline-objects-api-openapi.yml
- filename: hevo-pipelines-api-openapi.yml
  format: yaml
  label: Hevo Pipelines API
  slug: hevo-pipelines-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hevo/openapi/hevo-pipelines-api-openapi.yml
- filename: hevo-schema-mappings-api-openapi.yml
  format: yaml
  label: Hevo Schema Mappings API
  slug: hevo-schema-mappings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hevo/openapi/hevo-schema-mappings-api-openapi.yml
- filename: hevo-transformations-api-openapi.yml
  format: yaml
  label: Hevo Transformations API
  slug: hevo-transformations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hevo/openapi/hevo-transformations-api-openapi.yml
- filename: hevo-users-api-openapi.yml
  format: yaml
  label: Hevo Users API
  slug: hevo-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hevo/openapi/hevo-users-api-openapi.yml
- filename: hevo-workflows-api-openapi.yml
  format: yaml
  label: Hevo Workflows API
  slug: hevo-workflows-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hevo/openapi/hevo-workflows-api-openapi.yml
auth_types: []
description: Hevo Data APIs allow users to manage their Pipelines in Hevo.<br/><br/>API Key and API Secret can be generated from `Account` > `API Keys` on Hevo UI.<br/>The key and secret generated should be used as Basic auth username and password to authenticate access.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Hevo Authentication
name_suffix: Authentication
oauth_flows: []
overview: Hevo declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Hevo
provider_slug: hevo
scheme_count: 1
schemes:
- evidence: The key and secret generated should be used as Basic auth username and password to authenticate access.
  header: Authorization
  how_to_obtain: Generate API Key and API Secret from `Account` > `API Keys` in the Hevo UI.
  location: header
  name: BasicAuth
  type: http-basic
slug: hevo-authentication
source_filename: hevo-authentication.yml
source_heading: Authentication Profile
source_url: https://api-docs.hevodata.com/reference/getalloauthaccounts.md
source_yaml: "generated: '2026-12-03'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://api-docs.hevodata.com/reference/getalloauthaccounts.md\nsources:\n- https://api-docs.hevodata.com/reference/getalloauthaccounts.md\n- https://api-docs.hevodata.com/reference/getoauthaccount.md\n- https://api-docs.hevodata.com/reference/deleteoauthaccount.md\n- https://api-docs.hevodata.com/reference/authentication\ndescription: Hevo Data APIs allow users to manage their Pipelines in Hevo.<br/><br/>API Key and API Secret can be generated from `Account` > `API\n  Keys` on Hevo UI.<br/>The key and secret generated should be used as Basic auth username and password to authenticate access.\nschemes:\n- type: http-basic\n  name: BasicAuth\n  evidence: The key and secret generated should be used as Basic auth username and password to authenticate access.\n  location: header\n  header: Authorization\n  how_to_obtain: Generate API Key and API Secret from `Account` > `API Keys` in\
  \ the Hevo UI.\ndocs: https://api-docs.hevodata.com/reference/getalloauthaccounts.md\n"
source_yaml_url: https://artifacts.apis.io/hevo/authentication/hevo-authentication.yml
summary_line: 1 scheme
tags:
- Data Integration
- ETL
- Data Pipeline
- Software-as-a-Service
- Automation
---
