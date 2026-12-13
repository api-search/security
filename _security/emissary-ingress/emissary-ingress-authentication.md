---
anonymous_access: false
api_key_in: []
api_specs:
- filename: emissary-ingress-host-api-openapi.yml
  format: yaml
  label: Emissary-Ingress Host API
  slug: emissary-ingress-host-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/emissary-ingress/openapi/emissary-ingress-host-api-openapi.yml
- filename: emissary-ingress-mapping-api-openapi.yml
  format: yaml
  label: Emissary-Ingress Mapping API
  slug: emissary-ingress-mapping-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/emissary-ingress/openapi/emissary-ingress-mapping-api-openapi.yml
- filename: emissary-ingress-ratelimitservice-api-openapi.yml
  format: yaml
  label: Emissary-Ingress RateLimitService API
  slug: emissary-ingress-ratelimitservice-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/emissary-ingress/openapi/emissary-ingress-ratelimitservice-api-openapi.yml
- filename: emissary-ingress-tlscontext-api-openapi.yml
  format: yaml
  label: Emissary-Ingress TLSContext API
  slug: emissary-ingress-tlscontext-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/emissary-ingress/openapi/emissary-ingress-tlscontext-api-openapi.yml
- filename: emissary-ingress-auth-service-api-openapi.yml
  format: yaml
  label: Emissary-Ingress Auth Service API
  slug: emissary-ingress-auth-service-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/emissary-ingress/openapi/emissary-ingress-auth-service-api-openapi.yml
auth_types: []
description: Authentication methods for Edge Daemons to the Edge Reactor
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Emissary-Ingress Authentication
name_suffix: Authentication
oauth_flows: []
overview: Emissary-Ingress declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Emissary-Ingress
provider_slug: emissary-ingress
scheme_count: 2
schemes:
- evidence: mTLS serves daemons that present one of the active certificates enrolled on the page.
  name: mTLS
  type: mtls
- evidence: Keyless serves daemons that present no certificate, and every daemon while mTLS is off.
  name: Keyless
  type: other
slug: emissary-ingress-authentication
source_filename: emissary-ingress-authentication.yml
source_heading: Authentication Profile
source_url: https://documentation.gravitee.io/edge-management/connect/configure-daemon-authentication.md
source_yaml: "generated: '2026-12-09'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://documentation.gravitee.io/edge-management/connect/configure-daemon-authentication.md\nsources:\n- https://documentation.gravitee.io/edge-management/connect/configure-daemon-authentication.md\n- https://documentation.gravitee.io/gravitee-cloud/guides/account-token.md\n- https://documentation.gravitee.io/gravitee-cloud/guides/cloud-tokens.md\n- https://documentation.gravitee.io/gravitee-cloud/getting-started/llms.txt\ndescription: Authentication methods for Edge Daemons to the Edge Reactor\nschemes:\n- type: mtls\n  name: mTLS\n  evidence: mTLS serves daemons that present one of the active certificates enrolled on the page.\n- type: other\n  name: Keyless\n  evidence: Keyless serves daemons that present no certificate, and every daemon while mTLS is off.\ndocs: https://documentation.gravitee.io/edge-management/connect/configure-daemon-authentication.md\n"
source_yaml_url: https://artifacts.apis.io/emissary-ingress/authentication/emissary-ingress-authentication.yml
summary_line: 2 schemes
tags:
- API Gateway
- Cloud-Native
- Envoy
- Incubating
- Ingress
- Kubernetes
---
