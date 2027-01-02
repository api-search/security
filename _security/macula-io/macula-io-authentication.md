---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 5
method: searched
name: Macula Authentication
name_suffix: Authentication
oauth_flows: []
overview: Macula declares 5 security scheme(s) across its OpenAPI definitions.
provider_name: Macula
provider_slug: macula-io
scheme_count: 5
schemes:
- description: client, station and realm each have their own node identity, a key stored once per node (ML-DSA, profile pq_hybrid); a client names each station it dials by address and by the node_id that station must prove.
  name: node-identity
  type: mutualKey
- description: A realm admits members and issues them capability tokens (UCANs) signed with the realm key and bound to the member node_id; gated procedures refuse a call without one (code=unauthorized).
  name: realm-ucan
  type: capabilityToken
- description: A client that works with a realm organisations pins that realm public key when it connects; io.macula publishes it at https://realm.macula.io/.well-known/macula-realm.json.
  name: realm-key-pinning
  type: publicKeyPinning
- description: mesh_join_realm / macula-cli realm join return a link and QR code; a person confirms at realm.macula.io and the node stores an org identity, realm certificate and refresh token.
  name: realm-device-join
  type: deviceAuthorization
- description: The io.macula realm serves OpenID Connect discovery (read from the published document; endpoints not called).
  flows:
  - authorization_code
  id_token_signing_alg: ES256
  issuer: https://realm.macula.io
  name: realm-oidc
  openIdConnectUrl: https://realm.macula.io/.well-known/openid-configuration
  pkce: S256
  scopes:
  - openid
  - email
  - profile
  token_endpoint_auth_methods:
  - client_secret_basic
  - client_secret_post
  type: openIdConnect
slug: macula-io-authentication
source_filename: macula-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource: https://macula.io/docs; https://realm.macula.io/.well-known/openid-configuration\ndocs: https://macula.io/docs\nsummary: No API keys or OAuth. Each client, station and realm has a post-quantum node identity key; stations are trusted only by the node_id they prove; realms sign org directories and issue UCAN capability\n  tokens bound to a member node_id.\nschemes:\n- name: node-identity\n  type: mutualKey\n  description: client, station and realm each have their own node identity, a key stored once per node (ML-DSA, profile pq_hybrid); a client names each station it dials by address and by the node_id that\n    station must prove.\n- name: realm-ucan\n  type: capabilityToken\n  description: A realm admits members and issues them capability tokens (UCANs) signed with the realm key and bound to the member node_id; gated procedures refuse a call without one (code=unauthorized).\n- name: realm-key-pinning\n  type: publicKeyPinning\n\
  \  description: A client that works with a realm organisations pins that realm public key when it connects; io.macula publishes it at https://realm.macula.io/.well-known/macula-realm.json.\n- name: realm-device-join\n  type: deviceAuthorization\n  description: mesh_join_realm / macula-cli realm join return a link and QR code; a person confirms at realm.macula.io and the node stores an org identity, realm certificate and refresh token.\n- name: realm-oidc\n  type: openIdConnect\n  openIdConnectUrl: https://realm.macula.io/.well-known/openid-configuration\n  issuer: https://realm.macula.io\n  flows:\n  - authorization_code\n  pkce: S256\n  token_endpoint_auth_methods:\n  - client_secret_basic\n  - client_secret_post\n  scopes:\n  - openid\n  - email\n  - profile\n  id_token_signing_alg: ES256\n  description: The io.macula realm serves OpenID Connect discovery (read from the published document; endpoints not called).\n"
source_yaml_url: https://artifacts.apis.io/macula-io/authentication/macula-io-authentication.yml
summary_line: 5 schemes
tags:
- Company
- Mesh Networking
- Post-Quantum Cryptography
- Peer-to-Peer
- QUIC
- MCP
- AI Agents
- Identity
- Open Source
- Erlang
---
