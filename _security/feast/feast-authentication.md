---
anonymous_access: false
api_key_in: []
api_specs:
- filename: feast-openapi-generated.yml
  format: yaml
  label: Feast API
  slug: feast-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/feast/openapi/_ae-authored/feast-openapi-generated.yml
auth_types: []
description: Feast uses Kubernetes bearer tokens for authentication.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Feast Authentication
name_suffix: Authentication
oauth_flows: []
overview: Feast declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Feast
provider_slug: feast
scheme_count: 1
schemes:
- evidence: All HTTP/gRPC requests to Feast services must include a valid Kubernetes bearer token in the `Authorization` header.
  header: Authorization
  how_to_obtain: Provide the token via environment variable `LOCAL_K8S_TOKEN`, configuration file `auth.user_token`, direct `KubernetesAuthConfig`, or service account token file `/var/run/secrets/kubernetes.io/serviceaccount/token` as described in the User token provisioning guide.
  location: header
  name: Kubernetes bearer token
  type: http-bearer
slug: feast-authentication
source_filename: feast-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.feast.dev/master/reference/kubernetes_auth_setup.md
source_yaml: "generated: '2026-12-01'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.feast.dev/master/reference/kubernetes_auth_setup.md\nsources:\n- https://docs.feast.dev/master/reference/kubernetes_auth_setup.md\n- https://docs.feast.dev/master/reference/user_token_provisioning.md\n- https://docs.feast.dev/reference/kubernetes_auth_setup\n- https://docs.feast.dev/reference/user_token_provisioning\ndescription: Feast uses Kubernetes bearer tokens for authentication.\nschemes:\n- type: http-bearer\n  name: Kubernetes bearer token\n  evidence: All HTTP/gRPC requests to Feast services must include a valid Kubernetes bearer token in the `Authorization` header.\n  location: header\n  header: Authorization\n  how_to_obtain: Provide the token via environment variable `LOCAL_K8S_TOKEN`, configuration file `auth.user_token`, direct `KubernetesAuthConfig`,\n    or service account token file `/var/run/secrets/kubernetes.io/serviceaccount/token` as described\
  \ in the User token provisioning guide.\nnote: No OAuth2 flows or other authentication types are documented.\ndocs: https://docs.feast.dev/master/reference/kubernetes_auth_setup.md\n"
source_yaml_url: https://artifacts.apis.io/feast/authentication/feast-authentication.yml
summary_line: 1 scheme
tags:
- Feature Store
- Machine Learning
- Real‑Time Recommendations
- Fraud Prevention
- Risk Scoring
- Customer Segmentation
---
