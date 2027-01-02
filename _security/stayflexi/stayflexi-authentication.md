---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Stayflexi Authentication
name_suffix: Authentication
oauth_flows: []
overview: Stayflexi declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Stayflexi
provider_slug: stayflexi
scheme_count: 1
schemes:
- consent: per-hotel; the hotel admin approves each partner request in API connections
  description: '"Credentials — Your API credentials." and "Developer Portal — Create API keys and read the API guide. For IT staff only."'
  evidence:
  - https://stayflexi.com/docs/property-configuration.md
  - https://stayflexi.com/docs/access-control-permissions.md
  issued_at: Stayflexi PMS -> Developer -> Credentials
  name: Developer portal API credentials
  type: unknown
slug: stayflexi-authentication
source_filename: stayflexi-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: searched\nsource: https://stayflexi.com/docs/property-configuration\ndocs: https://stayflexi.com/docs/property-configuration\nsummary: Stayflexi documents a partner API (the Channel Manager API) whose credentials are issued inside the PMS Developer portal. Partners request access to a specific hotel (\"Connect a hotel\") and the hotel admin approves or rejects the request under Users and controls -> API connections, and can disconnect a partner at any time. The API documentation itself sits inside the logged-in Developer portal and is not public, so the credential type and transport are not published.\nschemes:\n- name: Developer portal API credentials\n  type: unknown\n  description: '\"Credentials — Your API credentials.\" and \"Developer Portal — Create API keys and read the API guide. For IT staff only.\"'\n  issued_at: Stayflexi PMS -> Developer -> Credentials\n  consent: per-hotel; the hotel admin approves each partner request in API connections\n\
  \  evidence:\n  - https://stayflexi.com/docs/property-configuration.md\n  - https://stayflexi.com/docs/access-control-permissions.md\n"
source_yaml_url: https://artifacts.apis.io/stayflexi/authentication/stayflexi-authentication.yml
summary_line: 1 scheme
tags:
- Hospitality
- Hotel Management
- AI Agents
- Property Management System
- Revenue Management
- Channel Manager
- Booking Engine
- Hotels
- Vacation Rentals
---
