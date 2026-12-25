---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: SAMMY Labs Authentication
name_suffix: Authentication
oauth_flows: []
overview: SAMMY Labs declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: SAMMY Labs
provider_slug: sammy-labs
scheme_count: 2
schemes:
- bearerFormat: JWT
  description: '"SAMMY requires JWT authentication." The React SDK is configured with auth.token (a JWT obtained "from your authentication system or SAMMY Labs API"), auth.baseUrl (default https://api.sammylabs.com) and an onTokenExpired refresh callback. How the token is transmitted on the wire is not documented.'
  name: jwt
  scheme: bearer
  type: http
  used_by: '@sammy-labs/sammy-three SDK'
- description: API keys are generated in the SAMMY admin dashboard (app.sammylabs.com, Organisation Settings > API Keys tab). The Jira integration sends them as an Authorization header with value `Bearer [YOUR_SAMMY_API_KEY]` to https://api.sammylabs.com/api/v1/ingest/ticket/jira.
  name: sammy_api_key
  scheme: bearer
  type: http
  used_by: Jira ticket-ingest webhook
slug: sammy-labs-authentication
source_filename: sammy-labs-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: searched\nsource:\n- https://docs.sammylabs.com/quickstart.md\n- https://docs.sammylabs.com/integrations/jira.md\ndocs: https://docs.sammylabs.com/quickstart#authentication\nschemes:\n- name: jwt\n  type: http\n  scheme: bearer\n  bearerFormat: JWT\n  description: \"\\\"SAMMY requires JWT authentication.\\\" The React SDK is configured with auth.token (a JWT obtained \\\"from your authentication system or SAMMY Labs API\\\"), auth.baseUrl (default https://api.sammylabs.com) and an onTokenExpired refresh callback. How the token is transmitted on the wire is not documented.\"\n  used_by: '@sammy-labs/sammy-three SDK'\n- name: sammy_api_key\n  type: http\n  scheme: bearer\n  description: API keys are generated in the SAMMY admin dashboard (app.sammylabs.com, Organisation Settings > API Keys tab). The Jira integration sends them as an Authorization header with value `Bearer [YOUR_SAMMY_API_KEY]` to https://api.sammylabs.com/api/v1/ingest/ticket/jira.\n\
  \  used_by: Jira ticket-ingest webhook\nnote: No OpenAPI or OAuth for SAMMY's own API is published. The Slack integration requests Slack bot scopes (app_mentions:read, chat:write, files:read, channels:history) on Slack, which are Slack's scopes, not SAMMY API scopes, so no scopes artifact is written.\n"
source_yaml_url: https://artifacts.apis.io/sammy-labs/authentication/sammy-labs-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Artificial Intelligence
- Compliance
- Legal Technology
- Regulatory Technology
- AI Agents
- SDK
---
