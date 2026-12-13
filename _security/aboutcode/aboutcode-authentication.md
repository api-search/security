---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: aboutcode-advisories-api-openapi.yml
  format: yaml
  label: AboutCode Advisories API
  slug: aboutcode-advisories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aboutcode/openapi/aboutcode-advisories-api-openapi.yml
- filename: aboutcode-affected-by-advisories-api-openapi.yml
  format: yaml
  label: AboutCode Affected By Advisories API
  slug: aboutcode-affected-by-advisories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aboutcode/openapi/aboutcode-affected-by-advisories-api-openapi.yml
- filename: aboutcode-fixing-advisories-api-openapi.yml
  format: yaml
  label: AboutCode Fixing Advisories API
  slug: aboutcode-fixing-advisories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aboutcode/openapi/aboutcode-fixing-advisories-api-openapi.yml
- filename: aboutcode-from-purl-api-openapi.yml
  format: yaml
  label: AboutCode From Purl API
  slug: aboutcode-from-purl-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aboutcode/openapi/aboutcode-from-purl-api-openapi.yml
- filename: aboutcode-package-types-api-openapi.yml
  format: yaml
  label: AboutCode Package Types API
  slug: aboutcode-package-types-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aboutcode/openapi/aboutcode-package-types-api-openapi.yml
- filename: aboutcode-resources-api-openapi.yml
  format: yaml
  label: AboutCode Resources API
  slug: aboutcode-resources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aboutcode/openapi/aboutcode-resources-api-openapi.yml
- filename: aboutcode-to-purl-api-openapi.yml
  format: yaml
  label: AboutCode To Purl API
  slug: aboutcode-to-purl-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aboutcode/openapi/aboutcode-to-purl-api-openapi.yml
- filename: aboutcode-users-api-openapi.yml
  format: yaml
  label: AboutCode Users API
  slug: aboutcode-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aboutcode/openapi/aboutcode-users-api-openapi.yml
- filename: aboutcode-validate-api-openapi.yml
  format: yaml
  label: AboutCode Validate API
  slug: aboutcode-validate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aboutcode/openapi/aboutcode-validate-api-openapi.yml
- filename: aboutcode-packages-api-openapi.yml
  format: yaml
  label: AboutCode Packages API
  slug: aboutcode-packages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aboutcode/openapi/aboutcode-packages-api-openapi.yml
auth_types:
- apiKey
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: AboutCode Authentication
name_suffix: Authentication
oauth_flows: []
overview: AboutCode secures its APIs with apiKey across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: AboutCode
provider_slug: aboutcode
scheme_count: 1
schemes:
- description: Token-based authentication with required prefix "Token"
  in: header
  name: tokenAuth
  parameter: Authorization
  sources:
  - openapi/aboutcode-purldb-openapi.yml
  - openapi/aboutcode-vulnerablecode-openapi.yml
  type: apiKey
slug: aboutcode-authentication
source_filename: aboutcode-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-24'\nmethod: derived\nsource: openapi/aboutcode-purldb-openapi.yml, openapi/aboutcode-vulnerablecode-openapi.yml\nsummary:\n  types:\n  - apiKey\n  api_key_in:\n  - header\nschemes:\n- name: tokenAuth\n  type: apiKey\n  in: header\n  parameter: Authorization\n  description: Token-based authentication with required prefix \"Token\"\n  sources:\n  - openapi/aboutcode-purldb-openapi.yml\n  - openapi/aboutcode-vulnerablecode-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/aboutcode/authentication/aboutcode-authentication.yml
summary_line: apiKey · 1 scheme
tags:
- Open Source
- Software Composition Analysis
- Vulnerabilities
- Licenses
- Package URL
- SBOM
- Security
---
