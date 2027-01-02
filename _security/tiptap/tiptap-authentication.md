---
anonymous_access: false
api_key_in: []
api_specs:
- filename: tiptap-collaboration-openapi-generated.yml
  format: yaml
  label: Tiptap Documents REST API
  slug: tiptap-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tiptap/openapi/_ae-authored/tiptap-collaboration-openapi-generated.yml
- filename: tiptap-ai-openapi-generated.yml
  format: yaml
  label: Tiptap Server AI Toolkit REST API
  slug: tiptap-ai-toolkit-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tiptap/openapi/_ae-authored/tiptap-ai-openapi-generated.yml
- filename: tiptap-v2-openapi-generated.yml
  format: yaml
  label: Tiptap Collaboration API (2.x documentation)
  slug: v2-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tiptap/openapi/_ae-authored/tiptap-v2-openapi-generated.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Tiptap Authentication
name_suffix: Authentication
oauth_flows: []
overview: Tiptap declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Tiptap
provider_slug: tiptap
scheme_count: 2
schemes:
- applies_to:
  - Documents REST API
  - Conversion REST API
  - Server AI Toolkit REST API
  - Collaboration provider connections
  bearerFormat: JWT
  claims:
    aud: '"AI", "Convert", "Documents" (string or array)'
    exp: expiry
    iat: issued at
    iss: environment hash ID
    permissions: list of {action, resource, constraints}
    sub: user (required for some Documents API writes)
  header: 'Authorization: Bearer <jwt>'
  name: Tiptap JWT
  note: Tokens are signed server-side by the customer; the docs advise keeping an unconstrained Documents:Api:All token short-lived and server-side.
  permissions:
    AI:
    - AI:Generation
    - AI:Toolkit
    Convert:
    - Convert:Import:Docx
    - Convert:Export:Docx
    - Convert:Import:Markdown
    - Convert:Export:Markdown
    - Convert:Export:Doc
    - Convert:Export:Odt
    - Convert:Export:Epub
    - Convert:Export:Pdf
    - Convert:Fonts
    Documents:
    - Documents:Read
    - Documents:Write
    - Documents:Comment
    Documents REST API:
    - Documents:Api:Write
    - Documents:Api:Comment
    - Documents:Api:ActAsUser
    - Documents:Api:All
  scheme: bearer
  signing:
    default: ES256 asymmetric key pair
    spec: RFC 7519
  type: http
- docs: https://tiptap.dev/docs/authentication/legacy
  name: Legacy App ID + per-service secret
  note: Previous per-service model; migration guide maps it onto unified JWT authentication.
  status: legacy
  type: apiKey
slug: tiptap-authentication
source_filename: tiptap-authentication.yml
source_heading: Authentication Profile
source_url: https://tiptap.dev/docs/authentication
source_yaml: "name: Tiptap authentication\ngenerated: '2026-12-24'\nmethod: searched\nsource: https://tiptap.dev/docs/authentication\ndocs: https://tiptap.dev/docs/authentication\nsources:\n- https://tiptap.dev/docs/authentication\n- https://tiptap.dev/docs/collaboration/getting-started/authenticate\n- https://tiptap.dev/docs/authentication/legacy\n- https://tiptap.dev/docs/authentication/migrate\nschemes:\n- name: Tiptap JWT\n  type: http\n  scheme: bearer\n  bearerFormat: JWT\n  header: 'Authorization: Bearer <jwt>'\n  signing:\n    default: ES256 asymmetric key pair\n    spec: RFC 7519\n  claims:\n    iss: environment hash ID\n    aud: '\"AI\", \"Convert\", \"Documents\" (string or array)'\n    iat: issued at\n    exp: expiry\n    sub: user (required for some Documents API writes)\n    permissions: list of {action, resource, constraints}\n  applies_to:\n  - Documents REST API\n  - Conversion REST API\n  - Server AI Toolkit REST API\n  - Collaboration provider connections\n  permissions:\n\
  \    Documents:\n    - Documents:Read\n    - Documents:Write\n    - Documents:Comment\n    Documents REST API:\n    - Documents:Api:Write\n    - Documents:Api:Comment\n    - Documents:Api:ActAsUser\n    - Documents:Api:All\n    Convert:\n    - Convert:Import:Docx\n    - Convert:Export:Docx\n    - Convert:Import:Markdown\n    - Convert:Export:Markdown\n    - Convert:Export:Doc\n    - Convert:Export:Odt\n    - Convert:Export:Epub\n    - Convert:Export:Pdf\n    - Convert:Fonts\n    AI:\n    - AI:Generation\n    - AI:Toolkit\n  note: Tokens are signed server-side by the customer; the docs advise keeping an unconstrained Documents:Api:All token short-lived and server-side.\n- name: Legacy App ID + per-service secret\n  type: apiKey\n  status: legacy\n  docs: https://tiptap.dev/docs/authentication/legacy\n  note: Previous per-service model; migration guide maps it onto unified JWT authentication.\nrevocation:\n  operation: POST /api/admin/revokeJwt\n  docs: https://tiptap.dev/docs/collaboration/documents/rest-api\n"
source_yaml_url: https://artifacts.apis.io/tiptap/authentication/tiptap-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Rich Text Editor
- Collaboration
- Document Conversion
- Documents
- Comments
- AI Agents
- Open Source
- Developer Tools
- Real-Time
---
