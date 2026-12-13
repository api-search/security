---
anonymous_access: false
api_key_in: []
api_specs:
- filename: rxresu-me-agent-api-openapi.yml
  format: yaml
  label: Reactive Resume Agent API
  slug: rxresu-me-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rxresu-me/openapi/rxresu-me-agent-api-openapi.yml
- filename: rxresu-me-ai-api-openapi.yml
  format: yaml
  label: Reactive Resume AI API
  slug: rxresu-me-ai-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rxresu-me/openapi/rxresu-me-ai-api-openapi.yml
- filename: rxresu-me-ai-providers-api-openapi.yml
  format: yaml
  label: Reactive Resume AI Providers API
  slug: rxresu-me-ai-providers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rxresu-me/openapi/rxresu-me-ai-providers-api-openapi.yml
- filename: rxresu-me-application-profile-api-openapi.yml
  format: yaml
  label: Reactive Resume Application Profile API
  slug: rxresu-me-application-profile-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rxresu-me/openapi/rxresu-me-application-profile-api-openapi.yml
- filename: rxresu-me-applications-api-openapi.yml
  format: yaml
  label: Reactive Resume Applications API
  slug: rxresu-me-applications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rxresu-me/openapi/rxresu-me-applications-api-openapi.yml
- filename: rxresu-me-authentication-api-openapi.yml
  format: yaml
  label: Reactive Resume Authentication API
  slug: rxresu-me-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rxresu-me/openapi/rxresu-me-authentication-api-openapi.yml
- filename: rxresu-me-career-api-openapi.yml
  format: yaml
  label: Reactive Resume Career API
  slug: rxresu-me-career-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rxresu-me/openapi/rxresu-me-career-api-openapi.yml
- filename: rxresu-me-checks-api-openapi.yml
  format: yaml
  label: Reactive Resume Checks API
  slug: rxresu-me-checks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rxresu-me/openapi/rxresu-me-checks-api-openapi.yml
- filename: rxresu-me-cover-letters-api-openapi.yml
  format: yaml
  label: Reactive Resume Cover Letters API
  slug: rxresu-me-cover-letters-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rxresu-me/openapi/rxresu-me-cover-letters-api-openapi.yml
- filename: rxresu-me-custom-domain-api-openapi.yml
  format: yaml
  label: Reactive Resume Custom Domain API
  slug: rxresu-me-custom-domain-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rxresu-me/openapi/rxresu-me-custom-domain-api-openapi.yml
- filename: rxresu-me-documents-api-openapi.yml
  format: yaml
  label: Reactive Resume Documents API
  slug: rxresu-me-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rxresu-me/openapi/rxresu-me-documents-api-openapi.yml
- filename: rxresu-me-feature-flags-api-openapi.yml
  format: yaml
  label: Reactive Resume Feature Flags API
  slug: rxresu-me-feature-flags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rxresu-me/openapi/rxresu-me-feature-flags-api-openapi.yml
- filename: rxresu-me-feedback-links-api-openapi.yml
  format: yaml
  label: Reactive Resume Feedback Links API
  slug: rxresu-me-feedback-links-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rxresu-me/openapi/rxresu-me-feedback-links-api-openapi.yml
- filename: rxresu-me-files-api-openapi.yml
  format: yaml
  label: Reactive Resume Files API
  slug: rxresu-me-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rxresu-me/openapi/rxresu-me-files-api-openapi.yml
- filename: rxresu-me-integrations-api-openapi.yml
  format: yaml
  label: Reactive Resume Integrations API
  slug: rxresu-me-integrations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rxresu-me/openapi/rxresu-me-integrations-api-openapi.yml
- filename: rxresu-me-platform-statistics-api-openapi.yml
  format: yaml
  label: Reactive Resume Platform Statistics API
  slug: rxresu-me-platform-statistics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rxresu-me/openapi/rxresu-me-platform-statistics-api-openapi.yml
- filename: rxresu-me-resume-sharing-api-openapi.yml
  format: yaml
  label: Reactive Resume Resume Sharing API
  slug: rxresu-me-resume-sharing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rxresu-me/openapi/rxresu-me-resume-sharing-api-openapi.yml
- filename: rxresu-me-resume-statistics-api-openapi.yml
  format: yaml
  label: Reactive Resume Resume Statistics API
  slug: rxresu-me-resume-statistics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rxresu-me/openapi/rxresu-me-resume-statistics-api-openapi.yml
- filename: rxresu-me-resumes-api-openapi.yml
  format: yaml
  label: Reactive Resume Resumes API
  slug: rxresu-me-resumes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rxresu-me/openapi/rxresu-me-resumes-api-openapi.yml
- filename: rxresu-me-system-api-openapi.yml
  format: yaml
  label: Reactive Resume System API
  slug: rxresu-me-system-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rxresu-me/openapi/rxresu-me-system-api-openapi.yml
auth_types: []
description: Reactive Resume API authentication methods
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: Reactive Resume Authentication
name_suffix: Authentication
oauth_flows: []
overview: Reactive Resume declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: Reactive Resume
provider_slug: rxresu-me
scheme_count: 3
schemes:
- evidence: The API key to authenticate requests.
  header: x-api-key
  location: header
  name: x-api-key
  type: apiKey
- evidence: An OAuth access token issued by this instance for its API/MCP resource.
  header: Authorization
  location: header
  name: bearerAuth
  type: http-bearer
- evidence: Browser session (secure deployments use the __Secure- prefix). Cookie requests must originate from this instance.
  header: better-auth.session_token
  location: cookie
  name: cookieAuth
  type: other
slug: rxresu-me-authentication
source_filename: rxresu-me-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.rxresu.me/guides/setting-up-two-factor-authentication.md
source_yaml: "generated: '2026-11-23'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.rxresu.me/guides/setting-up-two-factor-authentication.md\nsources:\n- https://docs.rxresu.me/guides/setting-up-two-factor-authentication.md\n- https://docs.rxresu.me/api-reference/authentication/get-your-profile.md\n- https://docs.rxresu.me/api-reference/authentication/update-your-profile.md\n- https://docs.rxresu.me/api-reference/authentication/list-your-api-keys.md\ndescription: Reactive Resume API authentication methods\nschemes:\n- type: apiKey\n  name: x-api-key\n  evidence: The API key to authenticate requests.\n  location: header\n  header: x-api-key\n- type: http-bearer\n  name: bearerAuth\n  evidence: An OAuth access token issued by this instance for its API/MCP resource.\n  location: header\n  header: Authorization\n- type: other\n  name: cookieAuth\n  evidence: Browser session (secure deployments use the __Secure- prefix). Cookie requests must originate from\
  \ this instance.\n  location: cookie\n  header: better-auth.session_token\ndocs: https://docs.rxresu.me/guides/setting-up-two-factor-authentication.md\n"
source_yaml_url: https://artifacts.apis.io/rxresu-me/authentication/rxresu-me-authentication.yml
summary_line: 3 schemes
tags:
- Open Source
- Resume Builder
- Career Management
- Accessibility
- Documentation
---
