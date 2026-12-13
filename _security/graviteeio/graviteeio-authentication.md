---
anonymous_access: false
api_key_in: []
api_specs:
- filename: graviteeio-openapi-generated.yml
  format: yaml
  label: Gravitee.io API
  slug: graviteeio-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/graviteeio/openapi/_ae-authored/graviteeio-openapi-generated.yml
auth_types: []
description: Authentication schemes for Gravitee as described in the provided documentation pages.
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Gravitee.io Authentication
name_suffix: Authentication
oauth_flows: []
overview: Gravitee.io declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Gravitee.io
provider_slug: graviteeio
scheme_count: 2
schemes:
- evidence: Both methods can be on at the same time, and at least one always stays on. The certificates come from your own PKI, and Gravitee never sees a private key.
  how_to_obtain: Enroll a leaf certificate in PEM format on the Daemon authentication page; the daemon presents this certificate when connecting.
  location: TLS handshake (certificate presented by client)
  name: mTLS
  type: mtls
- evidence: Keyless serves daemons that present no certificate, and every daemon while mTLS is off. It's on by default.
  how_to_obtain: No credential needed; authentication is allowed when the Keyless method is enabled.
  location: None (no credential required)
  name: Keyless
  type: keyless
slug: graviteeio-authentication
source_filename: graviteeio-authentication.yml
source_heading: Authentication Profile
source_url: https://documentation.gravitee.io/platform-management/organization/system-and-security/configure-console-authentication.md
source_yaml: "generated: '2026-12-03'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://documentation.gravitee.io/platform-management/organization/system-and-security/configure-console-authentication.md\nsources:\n- https://documentation.gravitee.io/platform-management/organization/system-and-security/configure-console-authentication.md\n- https://documentation.gravitee.io/platform-management/4.13/organization/system-and-security/configure-console-authentication.md\n- https://documentation.gravitee.io/edge-management/connect/configure-daemon-authentication.md\n- https://docs.gravitee.io/apim/1.x/apim_installguide_authentication_apim.html\ndescription: Authentication schemes for Gravitee as described in the provided documentation pages.\nschemes:\n- type: mtls\n  name: mTLS\n  evidence: Both methods can be on at the same time, and at least one always stays on. The certificates come from your own PKI, and Gravitee never\n    sees a private key.\n  location: TLS\
  \ handshake (certificate presented by client)\n  how_to_obtain: Enroll a leaf certificate in PEM format on the Daemon authentication page; the daemon presents this certificate when connecting.\n- type: keyless\n  name: Keyless\n  evidence: Keyless serves daemons that present no certificate, and every daemon while mTLS is off. It's on by default.\n  location: None (no credential required)\n  how_to_obtain: No credential needed; authentication is allowed when the Keyless method is enabled.\ndocs: https://documentation.gravitee.io/platform-management/organization/system-and-security/configure-console-authentication.md\n"
source_yaml_url: https://artifacts.apis.io/graviteeio/authentication/graviteeio-authentication.yml
summary_line: 2 schemes
tags:
- Company
- API Management
- AI Agent Management
- Platform
- Open Source
---
