---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: pkgseek-com-agent-api-openapi.yml
  format: yaml
  label: PkgSeek Agent API
  slug: pkgseek-com-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pkgseek-com/openapi/pkgseek-com-agent-api-openapi.yml
- filename: pkgseek-com-elf-api-openapi.yml
  format: yaml
  label: PkgSeek Elf API
  slug: pkgseek-com-elf-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pkgseek-com/openapi/pkgseek-com-elf-api-openapi.yml
- filename: pkgseek-com-files-api-openapi.yml
  format: yaml
  label: PkgSeek Files API
  slug: pkgseek-com-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pkgseek-com/openapi/pkgseek-com-files-api-openapi.yml
- filename: pkgseek-com-install-api-openapi.yml
  format: yaml
  label: PkgSeek Install API
  slug: pkgseek-com-install-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pkgseek-com/openapi/pkgseek-com-install-api-openapi.yml
- filename: pkgseek-com-management-api-openapi.yml
  format: yaml
  label: PkgSeek Management API
  slug: pkgseek-com-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pkgseek-com/openapi/pkgseek-com-management-api-openapi.yml
- filename: pkgseek-com-meta-api-openapi.yml
  format: yaml
  label: PkgSeek Meta API
  slug: pkgseek-com-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pkgseek-com/openapi/pkgseek-com-meta-api-openapi.yml
- filename: pkgseek-com-migration-api-openapi.yml
  format: yaml
  label: PkgSeek Migration API
  slug: pkgseek-com-migration-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pkgseek-com/openapi/pkgseek-com-migration-api-openapi.yml
- filename: pkgseek-com-openwrt-api-openapi.yml
  format: yaml
  label: PkgSeek Openwrt API
  slug: pkgseek-com-openwrt-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pkgseek-com/openapi/pkgseek-com-openwrt-api-openapi.yml
- filename: pkgseek-com-packages-api-openapi.yml
  format: yaml
  label: PkgSeek Packages API
  slug: pkgseek-com-packages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pkgseek-com/openapi/pkgseek-com-packages-api-openapi.yml
- filename: pkgseek-com-reports-api-openapi.yml
  format: yaml
  label: PkgSeek Reports API
  slug: pkgseek-com-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pkgseek-com/openapi/pkgseek-com-reports-api-openapi.yml
- filename: pkgseek-com-search-api-openapi.yml
  format: yaml
  label: PkgSeek Search API
  slug: pkgseek-com-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pkgseek-com/openapi/pkgseek-com-search-api-openapi.yml
- filename: pkgseek-com-security-api-openapi.yml
  format: yaml
  label: PkgSeek Security API
  slug: pkgseek-com-security-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pkgseek-com/openapi/pkgseek-com-security-api-openapi.yml
- filename: pkgseek-com-tools-api-openapi.yml
  format: yaml
  label: PkgSeek Tools API
  slug: pkgseek-com-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pkgseek-com/openapi/pkgseek-com-tools-api-openapi.yml
auth_types:
- apiKey
- http
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: derived
name: PkgSeek Authentication
name_suffix: Authentication
oauth_flows: []
overview: PkgSeek secures its APIs with apiKey and http across 3 declared security schemes, as derived from its OpenAPI definitions.
provider_name: PkgSeek
provider_slug: pkgseek-com
scheme_count: 3
schemes:
- name: admin_token
  scheme: bearer
  sources:
  - openapi/pkgseek-com-openapi.yml
  type: http
- in: header
  name: turnstile
  parameter: x-turnstile-token
  sources:
  - openapi/pkgseek-com-openapi.yml
  type: apiKey
- in: header
  name: watch_token
  parameter: x-watch-token
  sources:
  - openapi/pkgseek-com-openapi.yml
  type: apiKey
slug: pkgseek-com-authentication
source_filename: pkgseek-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-21'\nmethod: derived\nsource: openapi/pkgseek-com-openapi.yml\nsummary:\n  types:\n  - apiKey\n  - http\n  api_key_in:\n  - header\nschemes:\n- name: admin_token\n  type: http\n  scheme: bearer\n  sources:\n  - openapi/pkgseek-com-openapi.yml\n- name: turnstile\n  type: apiKey\n  in: header\n  parameter: x-turnstile-token\n  sources:\n  - openapi/pkgseek-com-openapi.yml\n- name: watch_token\n  type: apiKey\n  in: header\n  parameter: x-watch-token\n  sources:\n  - openapi/pkgseek-com-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/pkgseek-com/authentication/pkgseek-com-authentication.yml
summary_line: apiKey/http · 3 schemes
tags:
- Package
- Search
- Open Source
- Linux
- DevOps
---
