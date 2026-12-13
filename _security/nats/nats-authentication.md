---
anonymous_access: false
api_key_in: []
api_specs:
- filename: nats-messaging-asyncapi.yml
  format: yaml
  label: NATS Messaging API
  slug: nats-messaging-api
  spec_type: AsyncAPI
  url: https://artifacts.apis.io/nats/properties/nats-messaging-asyncapi.yml
- filename: nats-jetstream-api-asyncapi.yml
  format: yaml
  label: NATS JetStream Management API
  slug: nats-jetstream-management-api
  spec_type: AsyncAPI
  url: https://artifacts.apis.io/nats/properties/nats-jetstream-api-asyncapi.yml
- filename: nats-accounts-api-openapi.yml
  format: yaml
  label: NATS Accounts API
  slug: nats-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nats/openapi/nats-accounts-api-openapi.yml
- filename: nats-connections-api-openapi.yml
  format: yaml
  label: NATS Connections API
  slug: nats-connections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nats/openapi/nats-connections-api-openapi.yml
- filename: nats-gateways-api-openapi.yml
  format: yaml
  label: NATS Gateways API
  slug: nats-gateways-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nats/openapi/nats-gateways-api-openapi.yml
- filename: nats-health-api-openapi.yml
  format: yaml
  label: NATS Health API
  slug: nats-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nats/openapi/nats-health-api-openapi.yml
- filename: nats-jetstream-api-openapi.yml
  format: yaml
  label: NATS JetStream API
  slug: nats-jetstream-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nats/openapi/nats-jetstream-api-openapi.yml
- filename: nats-leaf-nodes-api-openapi.yml
  format: yaml
  label: NATS Leaf Nodes API
  slug: nats-leaf-nodes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nats/openapi/nats-leaf-nodes-api-openapi.yml
- filename: nats-routes-api-openapi.yml
  format: yaml
  label: NATS Routes API
  slug: nats-routes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nats/openapi/nats-routes-api-openapi.yml
- filename: nats-server-api-openapi.yml
  format: yaml
  label: NATS Server API
  slug: nats-server-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nats/openapi/nats-server-api-openapi.yml
- filename: nats-subscriptions-api-openapi.yml
  format: yaml
  label: NATS Subscriptions API
  slug: nats-subscriptions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nats/openapi/nats-subscriptions-api-openapi.yml
auth_types: []
description: Authentication schemes supported by NATS as described in the provided documentation pages.
kind: authentication
layout: security
mechanism_count: 4
method: searched
name: NATS Authentication
name_suffix: Authentication
oauth_flows: []
overview: NATS declares 4 security scheme(s) across its OpenAPI definitions.
provider_name: NATS
provider_slug: nats
scheme_count: 4
schemes:
- evidence: A client authenticates by sending its credentials at connect time. On the CLI that's two flags; in a client library it's two fields on the connect call.
  how_to_obtain: Configure a user entry in the server's authorization block with `user` and `password` fields, then provide the values via the client’s `--user` and `--password` flags (or equivalent library fields).
  name: user/password
  type: other
- evidence: 'NKey is a public-key credential: the user entry holds only a public NKey — it replaces the whole user/password pair, and the server rejects an entry that mixes them.'
  how_to_obtain: Generate an NKey pair with `nats auth nkey gen user --output user.nk`; add the printed public key to the server's user list, and have the client present the seed file (`--nkey user.nk`).
  name: NKey
  type: other
- evidence: 'token is a single shared secret with no username, set on the server''s top-level authorization block: `authorization { token: "shared-secret-rotate-me" }`.'
  how_to_obtain: Set a `token` field in the server configuration and provide the token to the client via the `--user` flag without a `--password` (the flag doubles as a token field).
  name: token
  type: other
- evidence: A client connects, presenting a token, say ord-token-123. The client isn't in auth_users, so the server doesn't consult its own user list at all.
  how_to_obtain: Provide a token to the client (e.g., via `--token "ord-token-123"`); the server forwards the token to an external auth service via `$SYS.REQ.USER.AUTH` for verification.
  name: auth callout token
  type: other
slug: nats-authentication
source_filename: nats-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.nats.io/learn/security/authentication-basics
source_yaml: "generated: '2026-12-10'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.nats.io/learn/security/authentication-basics\nsources:\n- https://docs.nats.io/learn/security/authentication-basics\n- https://docs.nats.io/learn/mqtt/auth-and-clustering\n- https://docs.nats.io/learn/resilient-clients/tls-and-auth\n- https://docs.nats.io/learn/security/auth-callout\ndescription: Authentication schemes supported by NATS as described in the provided documentation pages.\nschemes:\n- type: other\n  name: user/password\n  evidence: A client authenticates by sending its credentials at connect time. On the CLI that's two flags; in a client library it's two fields\n    on the connect call.\n  how_to_obtain: Configure a user entry in the server's authorization block with `user` and `password` fields, then provide the values via the\n    client’s `--user` and `--password` flags (or equivalent library fields).\n- type: other\n  name: NKey\n  evidence: 'NKey\
  \ is a public-key credential: the user entry holds only a public NKey — it replaces the whole user/password pair, and the server\n    rejects an entry that mixes them.'\n  how_to_obtain: Generate an NKey pair with `nats auth nkey gen user --output user.nk`; add the printed public key to the server's user list,\n    and have the client present the seed file (`--nkey user.nk`).\n- type: other\n  name: token\n  evidence: 'token is a single shared secret with no username, set on the server''s top-level authorization block: `authorization { token: \"shared-secret-rotate-me\"\n    }`.'\n  how_to_obtain: Set a `token` field in the server configuration and provide the token to the client via the `--user` flag without a `--password`\n    (the flag doubles as a token field).\n- type: other\n  name: auth callout token\n  evidence: A client connects, presenting a token, say ord-token-123. The client isn't in auth_users, so the server doesn't consult its own user\n    list at all.\n  how_to_obtain:\
  \ Provide a token to the client (e.g., via `--token \"ord-token-123\"`); the server forwards the token to an external auth service\n    via `$SYS.REQ.USER.AUTH` for verification.\ndocs: https://docs.nats.io/learn/security/authentication-basics\nnote: 1 extracted row(s) were dropped because their quote was not on the page.\n"
source_yaml_url: https://artifacts.apis.io/nats/authentication/nats-authentication.yml
summary_line: 4 schemes
tags:
- NATS
- Cloud-Native
- IoT
- Message Broker
- Microservices
- Pub/Sub
- Real-Time
---
