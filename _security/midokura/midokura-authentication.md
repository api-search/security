---
anonymous_access: false
api_key_in: []
api_specs:
- filename: midokura-service-operator-openapi-generated.yml
  format: yaml
  label: Midokura service operator API
  slug: service-operator-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/midokura/openapi/_ae-authored/midokura-service-operator-openapi-generated.yml
- filename: midokura-v25.1.2-openapi-generated.yml
  format: yaml
  label: Midokura v25.1.2 API
  slug: v25.1.2-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/midokura/openapi/_ae-authored/midokura-v25.1.2-openapi-generated.yml
auth_types: []
description: Authentication to GitHub Container Registry (ghcr.io) is performed by logging in with a GitHub Personal Access Token (PAT) using Docker or Podman.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Midokura Authentication
name_suffix: Authentication
oauth_flows: []
overview: Midokura declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Midokura
provider_slug: midokura
scheme_count: 1
schemes:
- evidence: echo "YOUR_GITHUB_TOKEN" | docker login ghcr.io -u YOUR_GITHUB_USERNAME --password-stdin
  header: Authorization
  how_to_obtain: Create a GitHub Personal Access Token (PAT) with at minimum the read:packages scope via GitHub Settings → Developer settings → Personal access tokens → Tokens (classic).
  location: header
  name: Docker/Podman login
  type: http-basic
slug: midokura-authentication
source_filename: midokura-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.midokura.com/docs/v25.1.2/service-operator/GHCR_AUTHENTICATION
source_yaml: "generated: '2026-11-30'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.midokura.com/docs/v25.1.2/service-operator/GHCR_AUTHENTICATION\nsources:\n- https://docs.midokura.com/docs/v25.1.2/service-operator/GHCR_AUTHENTICATION\n- https://docs.midokura.com/docs/v25.1.3/service-operator/GHCR_AUTHENTICATION\n- https://docs.midokura.com/docs/v25.1.5/service-operator/GHCR_AUTHENTICATION\n- https://docs.midokura.com/docs/v25.1.6/service-operator/GHCR_AUTHENTICATION\ndescription: Authentication to GitHub Container Registry (ghcr.io) is performed by logging in with a GitHub Personal Access Token (PAT) using\n  Docker or Podman.\nschemes:\n- type: http-basic\n  name: Docker/Podman login\n  evidence: echo \"YOUR_GITHUB_TOKEN\" | docker login ghcr.io -u YOUR_GITHUB_USERNAME --password-stdin\n  location: header\n  header: Authorization\n  how_to_obtain: Create a GitHub Personal Access Token (PAT) with at minimum the read:packages scope via GitHub Settings\
  \ → Developer settings\n    → Personal access tokens → Tokens (classic).\ndocs: https://docs.midokura.com/docs/v25.1.2/service-operator/GHCR_AUTHENTICATION\n"
source_yaml_url: https://artifacts.apis.io/midokura/authentication/midokura-authentication.yml
summary_line: 1 scheme
tags:
- Company
- GPU
- Artificial Intelligence
- HPC
- Cloud
---
