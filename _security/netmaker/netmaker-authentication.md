---
anonymous_access: false
api_key_in: []
api_specs:
- filename: netmaker-client-installation-openapi-generated.yml
  format: yaml
  label: Netmaker client installation API
  slug: client-installation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/netmaker/openapi/_ae-authored/netmaker-client-installation-openapi-generated.yml
- filename: netmaker-core-openapi-generated.yml
  format: yaml
  label: Netmaker core API
  slug: core-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/netmaker/openapi/_ae-authored/netmaker-core-openapi-generated.yml
- filename: netmaker-how-to-guides-openapi-generated.yml
  format: yaml
  label: Netmaker How To Guides API
  slug: how-to-guides-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/netmaker/openapi/_ae-authored/netmaker-how-to-guides-openapi-generated.yml
auth_types: []
description: Netmaker supports authentication via OAuth providers (Google, Okta, Microsoft Entra ID, OpenID Connect, GitHub).
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Netmaker Authentication
name_suffix: Authentication
oauth_flows: []
overview: Netmaker declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Netmaker
provider_slug: netmaker
scheme_count: 1
schemes:
- evidence: By integrating with an OAuth provider, your Netmaker users can log in via the provider, rather than the default simple auth.
  how_to_obtain: Configure the OAuth provider and set CLIENT_ID and CLIENT_SECRET in Netmaker environment variables.
  name: OAuth Provider
  type: oauth2
slug: netmaker-authentication
source_filename: netmaker-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.netmaker.io/docs/server-installation/integrating-oauth
source_yaml: "generated: '2026-12-16'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.netmaker.io/docs/server-installation/integrating-oauth\nsources:\n- https://docs.netmaker.io/docs/server-installation/integrating-oauth\n- https://docs.netmaker.io/docs/features/multi-factor-authentication-mfa\n- https://help.netmaker.io/en/articles/10006591-how-to-setup-internet-gw-exit-node-with-netmaker.md\n- https://help.netmaker.io/en/articles/9729139-setup-and-install-docker-netclient-on-openwrt.md\ndescription: Netmaker supports authentication via OAuth providers (Google, Okta, Microsoft Entra ID, OpenID Connect, GitHub).\nschemes:\n- type: oauth2\n  name: OAuth Provider\n  evidence: By integrating with an OAuth provider, your Netmaker users can log in via the provider, rather than the default simple auth.\n  how_to_obtain: Configure the OAuth provider and set CLIENT_ID and CLIENT_SECRET in Netmaker environment variables.\ndocs: https://docs.netmaker.io/docs/server-installation/integrating-oauth\n"
source_yaml_url: https://artifacts.apis.io/netmaker/authentication/netmaker-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Networking
- Zero Trust
- VPN
- Wire Guard
- Cloud
---
