---
anonymous_access: false
api_key_in: []
auth_types: []
description: Authentication schemes published on Radzen pages
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: Radzen Authentication
name_suffix: Authentication
oauth_flows: []
overview: Radzen declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: Radzen
provider_slug: radzen-com
scheme_count: 3
schemes:
- authorize_url: https://accounts.google.com/o/oauth2/auth
  evidence: 'Create REST data-source with OAuth authorization in Radzen with following settings:'
  name: Google Drive OAuth
  scopes:
  - https://www.googleapis.com/auth/drive
  type: oauth2
- evidence: API Key authorization for Swagger services
  name: Swagger API Key
  type: apiKey
- evidence: Windows Authentication is now available as way to authenticate application users.
  name: Windows Authentication
  type: other
slug: radzen-com-authentication
source_filename: radzen-com-authentication.yml
source_heading: Authentication Profile
source_url: https://www.radzen.com/blog/blazor-authentication-and-authorization-customizable-user-management.md
source_yaml: "generated: '2026-11-22'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://www.radzen.com/blog/blazor-authentication-and-authorization-customizable-user-management.md\nsources:\n- https://www.radzen.com/blog/blazor-authentication-and-authorization-customizable-user-management.md\n- https://www.radzen.com/blog/connect-to-google-drive-with-oauth.md\n- https://www.radzen.com/blog/radzen-1-12-update.md\n- https://www.radzen.com/blog/windows-authentication-material-dark-theme-blazor-built-in-multi-tenancy-and-more.md\ndescription: Authentication schemes published on Radzen pages\nschemes:\n- type: oauth2\n  name: Google Drive OAuth\n  evidence: 'Create REST data-source with OAuth authorization in Radzen with following settings:'\n  authorize_url: https://accounts.google.com/o/oauth2/auth\n  scopes:\n  - https://www.googleapis.com/auth/drive\n- type: apiKey\n  name: Swagger API Key\n  evidence: API Key authorization for Swagger services\n- type: other\n\
  \  name: Windows Authentication\n  evidence: Windows Authentication is now available as way to authenticate application users.\ndocs: https://www.radzen.com/blog/blazor-authentication-and-authorization-customizable-user-management.md\n"
source_yaml_url: https://artifacts.apis.io/radzen-com/authentication/radzen-com-authentication.yml
summary_line: 3 schemes
tags:
- Company
- Blazor
- Low-Code
- Artificial Intelligence
- Development
---
