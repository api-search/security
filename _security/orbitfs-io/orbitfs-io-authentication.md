---
anonymous_access: false
api_key_in: []
api_specs:
- filename: orbitfs-io-openapi-generated.yml
  format: yaml
  label: Orbit S3-Compatible API
  slug: orbit-s3-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/orbitfs-io/openapi/_ae-authored/orbitfs-io-openapi-generated.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Orbit Authentication
name_suffix: Authentication
oauth_flows: []
overview: Orbit declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Orbit
provider_slug: orbitfs-io
scheme_count: 2
schemes:
- applies_to: https://s3.orbitfs.io
  credentials: Access key ID (example prefix ULS...) and secret
  docs: https://docs.orbitfs.io/s3/connect
  name: sigv4
  notes: Presigned URLs supported; Signature Version 2 not supported. Every x-uls-* header sent must be included in the signature. Child-key creation must be header-signed with the body SHA-256 in x-amz-content-sha256; presigned and unsigned payloads are refused.
  region: auto
  scheme: AWS4-HMAC-SHA256
  type: http
- applies_to: https://mcp.orbitfs.io/mcp
  discovery:
  - https://mcp.orbitfs.io/.well-known/oauth-protected-resource/mcp
  - https://api.orbitfs.io/.well-known/oauth-authorization-server
  docs: https://docs.orbitfs.io/guides/agents
  flows:
    authorizationCode:
      authorizationUrl: https://api.orbitfs.io/oauth/authorize
      refreshUrl: https://api.orbitfs.io/oauth/token
      tokenUrl: https://api.orbitfs.io/oauth/token
  name: mcp-oauth
  notes: Metadata read from the published discovery documents (HTTP 200); the token/authorize endpoints were not called.
  pkce: S256
  registration_endpoint: https://api.orbitfs.io/oauth/register
  revocation_endpoint: https://api.orbitfs.io/oauth/revoke
  token_endpoint_auth_methods:
  - none
  type: oauth2
slug: orbitfs-io-authentication
source_filename: orbitfs-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource: https://docs.orbitfs.io/start/access-keys\ndocs: https://docs.orbitfs.io/start/access-keys\nsummary: 'S3 API: AWS Signature Version 4 with Orbit access keys (header signing, presigned URLs, UNSIGNED-PAYLOAD,\n  aws-chunked); Signature Version 2 is not supported. Keys can be limited to drives, a folder, an expiry and protected\n  instruction files, and child keys can be minted from a key via a signed POST /_uls/keys. MCP server: OAuth 2.x\n  authorization code with PKCE S256, public clients, dynamic client registration, 1-hour access tokens and rotating\n  30-day refresh tokens.'\nschemes:\n- name: sigv4\n  type: http\n  scheme: AWS4-HMAC-SHA256\n  applies_to: https://s3.orbitfs.io\n  region: auto\n  credentials: Access key ID (example prefix ULS...) and secret\n  docs: https://docs.orbitfs.io/s3/connect\n  notes: Presigned URLs supported; Signature Version 2 not supported. Every x-uls-* header sent must be included\n    in\
  \ the signature. Child-key creation must be header-signed with the body SHA-256 in x-amz-content-sha256; presigned\n    and unsigned payloads are refused.\n- name: mcp-oauth\n  type: oauth2\n  applies_to: https://mcp.orbitfs.io/mcp\n  flows:\n    authorizationCode:\n      authorizationUrl: https://api.orbitfs.io/oauth/authorize\n      tokenUrl: https://api.orbitfs.io/oauth/token\n      refreshUrl: https://api.orbitfs.io/oauth/token\n  pkce: S256\n  registration_endpoint: https://api.orbitfs.io/oauth/register\n  revocation_endpoint: https://api.orbitfs.io/oauth/revoke\n  token_endpoint_auth_methods:\n  - none\n  discovery:\n  - https://mcp.orbitfs.io/.well-known/oauth-protected-resource/mcp\n  - https://api.orbitfs.io/.well-known/oauth-authorization-server\n  docs: https://docs.orbitfs.io/guides/agents\n  notes: Metadata read from the published discovery documents (HTTP 200); the token/authorize endpoints were not\n    called.\n"
source_yaml_url: https://artifacts.apis.io/orbitfs-io/authentication/orbitfs-io-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Cloud Storage
- File Storage
- S3 Compatible
- MCP
- AI Agents
- Version Control
---
