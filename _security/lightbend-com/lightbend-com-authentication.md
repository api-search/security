---
anonymous_access: false
api_key_in: []
api_specs:
- filename: lightbend-com-akkacontrolplane-api-openapi.yml
  format: yaml
  label: Lightbend Akka Control Plane API
  slug: lightbend-com-akkacontrolplane-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lightbend-com/openapi/lightbend-com-akkacontrolplane-api-openapi.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: Lightbend Authentication
name_suffix: Authentication
oauth_flows: []
overview: Lightbend declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: Lightbend
provider_slug: lightbend-com
scheme_count: 3
schemes:
- description: Short-lived access token presented as a bearer token on federation-plane (gRPC, api.kalix.io:443) and control-plane (REST) calls.
  scheme: bearer
  type: http
- description: Long-lived refresh token exchanged for a short-lived access token via the Auth API (federation plane). User token grants access to all projects of the user (akka auth tokens create); service token grants access to a single project and is intended for CI/CD (akka projects tokens create). "Store the token value securely. It is shown only once."
  type: refresh-token
- description: Exchange an existing identity token, such as a GitHub Actions OIDC token or an Akka workload identity token, for an Akka access token; no long-lived Akka credential needs to be stored. Audience is a region, e.g. regions/gcp-us-east1.
  flow: token-exchange (RFC 8693)
  type: oauth2
slug: lightbend-com-authentication
source_filename: lightbend-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: searched\nsource: https://doc.akka.io/operations/platform-api.html.md\ndocs: https://doc.akka.io/operations/platform-api.html\nname: Akka Platform API authentication\nsummary: >-\n  \"All API calls require a short-lived access token\". The OpenAPI document declares no securitySchemes; every control plane\n  operation documents a 401 response.\nschemes:\n- type: http\n  scheme: bearer\n  description: Short-lived access token presented as a bearer token on federation-plane (gRPC, api.kalix.io:443) and control-plane (REST) calls.\n- type: refresh-token\n  description: >-\n    Long-lived refresh token exchanged for a short-lived access token via the Auth API (federation plane). User token grants\n    access to all projects of the user (akka auth tokens create); service token grants access to a single project and is\n    intended for CI/CD (akka projects tokens create). \"Store the token value securely. It is shown only once.\"\n- type: oauth2\n\
  \  flow: token-exchange (RFC 8693)\n  description: >-\n    Exchange an existing identity token, such as a GitHub Actions OIDC token or an Akka workload identity token, for an Akka\n    access token; no long-lived Akka credential needs to be stored. Audience is a region, e.g. regions/gcp-us-east1.\nenv_vars: [AKKA_TOKEN, AKKA_API_HOST, AKKA_OAUTH_TOKEN, AKKA_OAUTH_TOKEN_FILE, AKKA_OAUTH_TOKEN_AUDIENCE]\nrelated:\n- https://doc.akka.io/operations/automate.html\n- https://doc.akka.io/reference/jwts.html (JWT auth for services built with Akka, not the Platform API)\n"
source_yaml_url: https://artifacts.apis.io/lightbend-com/authentication/lightbend-com-authentication.yml
summary_line: 3 schemes
tags:
- Company
- Akka
- Distributed Systems
- Agentic AI
- JVM
- Reactive
- Microservices
- Event Sourcing
---
