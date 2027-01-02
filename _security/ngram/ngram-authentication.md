---
anonymous_access: false
api_key_in: []
api_specs:
- filename: ngram-openapi-generated.yml
  format: yaml
  label: ngram API
  slug: ngram-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ngram/openapi/_ae-authored/ngram-openapi-generated.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: ngram Authentication
name_suffix: Authentication
oauth_flows: []
overview: ngram declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: ngram
provider_slug: ngram
scheme_count: 2
schemes:
- bearer_format: ngs_
  description: 'Every signed-in user can create, test, and delete a self-service API key from Settings -> API Keys. Keys start with the prefix ngs_ and are sent on every request as "Authorization: Bearer ngs_...". The full key value is shown only at creation. A request without a valid key returns 401. The same credential is accepted by the REST API, MCP (when the client cannot do OAuth), Zapier and n8n. Video creation with an API key requires Basic or a higher paid plan and enough credits; a Free-plan key returns 403 on video create.'
  name: API key (Bearer)
  scheme: bearer
  scope: account
  source: https://www.ngram.com/docs/api/public-api-v1
  type: http
  where: https://www.ngram.com/app/settings/api-keys
- description: The ngram MCP server at https://mcp.ngram.com supports OAuth when the MCP client offers it ("choose OAuth and sign in to ngram when your client prompts you"). The docs do not publish the OAuth endpoints, scopes or client registration flow; the sign-in is driven by the client. A bearer API key is the documented fallback when the client accepts only a bearer token.
  name: MCP OAuth (hosted server)
  source: https://www.ngram.com/docs/mcp
  type: oauth2
slug: ngram-authentication
source_filename: ngram-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource:\n  - https://www.ngram.com/docs/getting-started\n  - https://www.ngram.com/docs/api/public-api-v1\n  - https://www.ngram.com/docs/mcp\ndocs: https://www.ngram.com/docs/api/public-api-v1\nadditional_docs:\n  - https://www.ngram.com/docs/getting-started\n  - https://www.ngram.com/docs/mcp\nschemes:\n  - type: http\n    scheme: bearer\n    bearer_format: ngs_\n    name: API key (Bearer)\n    description: >-\n      Every signed-in user can create, test, and delete a self-service API key\n      from Settings -> API Keys. Keys start with the prefix ngs_ and are sent on\n      every request as \"Authorization: Bearer ngs_...\". The full key value is\n      shown only at creation. A request without a valid key returns 401. The\n      same credential is accepted by the REST API, MCP (when the client cannot\n      do OAuth), Zapier and n8n. Video creation with an API key requires Basic\n      or a higher paid plan and enough credits;\
  \ a Free-plan key returns 403 on\n      video create.\n    scope: account\n    where: https://www.ngram.com/app/settings/api-keys\n    source: https://www.ngram.com/docs/api/public-api-v1\n  - type: oauth2\n    name: MCP OAuth (hosted server)\n    description: >-\n      The ngram MCP server at https://mcp.ngram.com supports OAuth when the MCP\n      client offers it (\"choose OAuth and sign in to ngram when your client\n      prompts you\"). The docs do not publish the OAuth endpoints, scopes or\n      client registration flow; the sign-in is driven by the client. A bearer\n      API key is the documented fallback when the client accepts only a bearer\n      token.\n    source: https://www.ngram.com/docs/mcp\nrotation:\n  description: >-\n    \"To replace a key, create a new one and then delete the old one on the same\n    page.\" There is no documented programmatic rotation endpoint; rotation is a\n    manual action in Settings -> API Keys.\n  source: https://www.ngram.com/docs/getting-started\n\
  notes: >-\n  Keys carry the same permissions as the account that created them. The\n  recommended places to store a key are the client's secure credentials field\n  or server-side secret store; the MCP docs explicitly warn against pasting the\n  key into a conversation.\n"
source_yaml_url: https://artifacts.apis.io/ngram/authentication/ngram-authentication.yml
summary_line: 2 schemes
tags:
- Artificial Intelligence
- Video
- Content Creation
- Software-as-a-Service
- Media
- Marketing
- Training
---
