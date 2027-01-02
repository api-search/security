---
anonymous_access: false
api_key_in: []
auth_types: []
description: 'Authentication for the Thoras dashboard is provided by an oauth2‑proxy sidecar. Two modes are supported:'
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: Thoras.ai Authentication
name_suffix: Authentication
oauth_flows: []
overview: Thoras.ai declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: Thoras.ai
provider_slug: thoras-ai
scheme_count: 3
schemes:
- evidence: OIDC login against your identity provider (Okta, Azure Entra ID, or any OIDC‑compliant provider). You provide the client credentials in a Secret you manage.
  flows:
  - authorization_code
  how_to_obtain: Create a Kubernetes Secret containing `client-id`, `client-secret`, and `cookie-secret`. Configure `thorasDashboard.auth.oidc.issuerURL`, `redirectURL`, and other fields in `values.yaml`.
  location: header
  name: oidc
  type: oauth2
- docs: https://docs.thoras.ai/guides/dashboard-auth/htpasswd.md
  evidence: '`htpasswd` (default): a username and password generated in-cluster'
  name: htpasswd
  note: Dashboard login via oauth2-proxy htpasswd file; credentials stored in the thoras-config-controller Secret.
  scheme: basic
  type: http
- docs: https://docs.thoras.ai/installation/credentials.md
  evidence: 'Thoras needs a handful of credentials to run: an internal API token, the dashboard login, and the bundled database password.'
  name: api-client-secret
  note: Internal component-to-component bearer token (apiClientSecret.enabled); Thoras APIs are internal.
  scheme: bearer
  type: http
slug: thoras-ai-authentication
source_filename: thoras-ai-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.thoras.ai/guides/dashboard-auth.md
source_yaml: "generated: '2026-12-24'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.thoras.ai/guides/dashboard-auth.md\nsources:\n- https://docs.thoras.ai/guides/dashboard-auth.md\n- https://docs.thoras.ai/installation/credentials.md\n- https://docs.thoras.ai/guides/dashboard-auth/htpasswd.md\n- https://docs.thoras.ai/guides/dashboard-auth/okta.md\ndescription: \"Authentication for the Thoras dashboard is provided by an oauth2\\u2011proxy sidecar. Two modes are supported:\"\nschemes:\n- type: oauth2\n  name: oidc\n  evidence: \"OIDC login against your identity provider (Okta, Azure Entra ID, or any OIDC\\u2011compliant provider). You provide the client credentials\\\n    \\ in a Secret you manage.\"\n  location: header\n  flows:\n  - authorization_code\n  how_to_obtain: Create a Kubernetes Secret containing `client-id`, `client-secret`, and `cookie-secret`. Configure `thorasDashboard.auth.oidc.issuerURL`,\n    `redirectURL`, and other fields in `values.yaml`.\n\
  - type: http\n  scheme: basic\n  name: htpasswd\n  evidence: '`htpasswd` (default): a username and password generated in-cluster'\n  docs: https://docs.thoras.ai/guides/dashboard-auth/htpasswd.md\n  note: Dashboard login via oauth2-proxy htpasswd file; credentials stored in the thoras-config-controller Secret.\n- type: http\n  scheme: bearer\n  name: api-client-secret\n  evidence: 'Thoras needs a handful of credentials to run: an internal API token, the dashboard login, and the bundled database password.'\n  docs: https://docs.thoras.ai/installation/credentials.md\n  note: Internal component-to-component bearer token (apiClientSecret.enabled); Thoras APIs are internal.\ndocs: https://docs.thoras.ai/guides/dashboard-auth.md\nnote: 1 extracted row(s) were dropped because their quote was not on the page.\n"
source_yaml_url: https://artifacts.apis.io/thoras-ai/authentication/thoras-ai-authentication.yml
summary_line: 3 schemes
tags:
- Company
- Kubernetes
- Cloud Cost Optimization
- Auto-Scaling
- GPU
- Artificial Intelligence
- Infrastructure
- FinOps
---
