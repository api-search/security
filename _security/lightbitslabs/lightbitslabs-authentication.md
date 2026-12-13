---
anonymous_access: false
api_key_in: []
auth_types: []
description: Authentication schemes documented for Lightbits Labs clusters.
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Lightbits Labs Authentication
name_suffix: Authentication
oauth_flows: []
overview: Lightbits Labs declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Lightbits Labs
provider_slug: lightbitslabs
scheme_count: 2
schemes:
- evidence: 'Device Authorization Flow: User mode - for users interacting directly with the Lightbits cluster using the Lightbits CLI utility.'
  flows:
  - device_authorization
  - client_credentials
  how_to_obtain: Configure IdP (ADFS) and client settings via Lightbits CLI or REST API, then use lbcli login for device flow or obtain JWT via client credentials flow.
  name: ADFS
  type: oauth2
- evidence: 'Device Authorization Flow: User mode - for users interacting directly with the Lightbits cluster using the Lightbits CLI utility.'
  flows:
  - device_authorization
  how_to_obtain: Configure Okta IdP and client settings via Lightbits CLI or REST API, then use lbcli login for device flow.
  name: Okta
  type: oauth2
slug: lightbitslabs-authentication
source_filename: lightbitslabs-authentication.yml
source_heading: Authentication Profile
source_url: https://documentation.lightbitslabs.com/lightbits-private-cloud/using-ssh-key-authentication.md
source_yaml: "generated: '2026-12-06'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://documentation.lightbitslabs.com/lightbits-private-cloud/using-ssh-key-authentication.md\nsources:\n- https://documentation.lightbitslabs.com/lightbits-private-cloud/using-ssh-key-authentication.md\n- https://documentation.lightbitslabs.com/lightbits-private-cloud/federated-authentication--adfs.md\n- https://documentation.lightbitslabs.com/lightbits-private-cloud/configuring-the-authentication-feature.md\n- https://documentation.lightbitslabs.com/lightbits-private-cloud/federated-authentication-with-okta.md\ndescription: Authentication schemes documented for Lightbits Labs clusters.\nschemes:\n- type: oauth2\n  name: ADFS\n  evidence: 'Device Authorization Flow: User mode - for users interacting directly with the Lightbits cluster using the Lightbits CLI utility.'\n  flows:\n  - device_authorization\n  - client_credentials\n  how_to_obtain: Configure IdP (ADFS) and client\
  \ settings via Lightbits CLI or REST API, then use lbcli login for device flow or obtain JWT via\n    client credentials flow.\n- type: oauth2\n  name: Okta\n  evidence: 'Device Authorization Flow: User mode - for users interacting directly with the Lightbits cluster using the Lightbits CLI utility.'\n  flows:\n  - device_authorization\n  how_to_obtain: Configure Okta IdP and client settings via Lightbits CLI or REST API, then use lbcli login for device flow.\ndocs: https://documentation.lightbitslabs.com/lightbits-private-cloud/using-ssh-key-authentication.md\n"
source_yaml_url: https://artifacts.apis.io/lightbitslabs/authentication/lightbitslabs-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Storage
- Artificial Intelligence
- Kubernetes
- Open Source
---
