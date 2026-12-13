---
anonymous_access: false
api_key_in: []
auth_types: []
description: Authentication mechanisms supported by TeamDev browsers
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: TeamDev Authentication
name_suffix: Authentication
oauth_flows: []
overview: TeamDev declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: TeamDev
provider_slug: teamdev-com
scheme_count: 2
schemes:
- evidence: To handle Proxy, Basic, Digest or NTLM authentication please use the `AuthenticateCallback`.
  how_to_obtain: Provide username and password via the AuthenticateCallback (or AuthenticateHandler in .NET) or cancel the request.
  name: Proxy, Basic, Digest, NTLM
  type: other
- evidence: At the start of an SSL or TLS session, the web server may require the client application to submit a client certificate for authentication.
  how_to_obtain: Select a client certificate using SelectClientCertificateCallback (or SelectCertificateHandler in .NET) or provide a custom certificate.
  location: TLS handshake
  name: HTTPS client certificate
  type: mtls
slug: teamdev-com-authentication
source_filename: teamdev-com-authentication.yml
source_heading: Authentication Profile
source_url: https://teamdev.com/jxbrowser/docs/guides/authentication/index.md
source_yaml: "generated: '2026-11-25'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://teamdev.com/jxbrowser/docs/guides/authentication/index.md\nsources:\n- https://teamdev.com/jxbrowser/docs/guides/authentication/index.md\n- https://teamdev.com/dotnetbrowser/docs/guides/gs/authentication/index.md\n- https://teamdev.com/mobrowser/docs/distribute/signing/index.md\n- https://teamdev.com/mobrowser/tutorials/distribution/azure-artifact-signing/index.md\ndescription: Authentication mechanisms supported by TeamDev browsers\nschemes:\n- type: other\n  name: Proxy, Basic, Digest, NTLM\n  evidence: To handle Proxy, Basic, Digest or NTLM authentication please use the `AuthenticateCallback`.\n  how_to_obtain: Provide username and password via the AuthenticateCallback (or AuthenticateHandler in .NET) or cancel the request.\n- type: mtls\n  name: HTTPS client certificate\n  evidence: At the start of an SSL or TLS session, the web server may require the client application\
  \ to submit a client certificate for authentication.\n  location: TLS handshake\n  how_to_obtain: Select a client certificate using SelectClientCertificateCallback (or SelectCertificateHandler in .NET) or provide a custom certificate.\ndocs: https://teamdev.com/jxbrowser/docs/guides/authentication/index.md\n"
source_yaml_url: https://artifacts.apis.io/teamdev-com/authentication/teamdev-com-authentication.yml
summary_line: 2 schemes
tags:
- Browser Integration
- Java Libraries
- Cross‑Platform Development
- Software Engineering Services
---
