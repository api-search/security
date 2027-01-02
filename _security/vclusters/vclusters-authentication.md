---
anonymous_access: false
api_key_in: []
api_specs:
- filename: vclusters-platform-openapi-generated.yml
  format: yaml
  label: vCluster Platform API
  slug: platform-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vclusters/openapi/_ae-authored/vclusters-platform-openapi-generated.yml
- filename: vclusters-vcluster-openapi-generated.yml
  format: yaml
  label: vCluster vCluster API
  slug: vcluster-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vclusters/openapi/_ae-authored/vclusters-vcluster-openapi-generated.yml
auth_types: []
description: Authentication schemes supported by vCluster Platform as documented.
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: vCluster Authentication
name_suffix: Authentication
oauth_flows: []
overview: vCluster declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: vCluster
provider_slug: vclusters
scheme_count: 2
schemes:
- evidence: 'Configure Microsoft Entra ID as your SSO provider using either: OIDC configuration SAML configuration'
  flows:
  - authorization_code
  how_to_obtain: Configure Microsoft Entra ID as an OIDC provider and supply client credentials in the platform configuration.
  name: Microsoft Entra ID OIDC
  type: oauth2
- evidence: GitHub Apps allow external services to authenticate users through GitHub's OAuth system.
  flows:
  - authorization_code
  how_to_obtain: Create a GitHub OAuth App, obtain the client ID and client secret, and configure them in the platform config.
  name: GitHub OAuth
  type: oauth2
slug: vclusters-authentication
source_filename: vclusters-authentication.yml
source_heading: Authentication Profile
source_url: https://www.vcluster.com/docs/platform/overview/auth-explanation
source_yaml: "generated: '2026-12-25'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://www.vcluster.com/docs/platform/overview/auth-explanation\nsources:\n- https://www.vcluster.com/docs/platform/overview/auth-explanation\n- https://www.vcluster.com/docs/platform/administer/authentication/reset-admin-password\n- https://www.vcluster.com/docs/platform/administer/authentication/single-sign-on\n- https://www.vcluster.com/docs/platform/vmetal/drivers/bare-metal/metal3/gpu-quickstart\ndescription: Authentication schemes supported by vCluster Platform as documented.\nschemes:\n- type: oauth2\n  name: Microsoft Entra ID OIDC\n  evidence: 'Configure Microsoft Entra ID as your SSO provider using either: OIDC configuration SAML configuration'\n  flows:\n  - authorization_code\n  how_to_obtain: Configure Microsoft Entra ID as an OIDC provider and supply client credentials in the platform configuration.\n- type: oauth2\n  name: GitHub OAuth\n  evidence: GitHub Apps allow\
  \ external services to authenticate users through GitHub's OAuth system.\n  flows:\n  - authorization_code\n  how_to_obtain: Create a GitHub OAuth App, obtain the client ID and client secret, and configure them in the platform config.\ndocs: https://www.vcluster.com/docs/platform/overview/auth-explanation\n"
source_yaml_url: https://artifacts.apis.io/vclusters/authentication/vclusters-authentication.yml
summary_line: 2 schemes
tags:
- Kubernetes
- Artificial Intelligence
- Multi-Tenant
- Cloud
- Compute
---
