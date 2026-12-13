---
anonymous_access: false
api_key_in: []
api_specs:
- filename: vpndetection-io-account-api-openapi.yml
  format: yaml
  label: VPNDetection Account API
  slug: vpndetection-io-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vpndetection-io/openapi/vpndetection-io-account-api-openapi.yml
- filename: vpndetection-io-api-keys-api-openapi.yml
  format: yaml
  label: VPNDetection API keys API
  slug: vpndetection-io-api-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vpndetection-io/openapi/vpndetection-io-api-keys-api-openapi.yml
- filename: vpndetection-io-authorization-api-openapi.yml
  format: yaml
  label: VPNDetection Authorization API
  slug: vpndetection-io-authorization-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vpndetection-io/openapi/vpndetection-io-authorization-api-openapi.yml
- filename: vpndetection-io-database-api-openapi.yml
  format: yaml
  label: VPNDetection Database API
  slug: vpndetection-io-database-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vpndetection-io/openapi/vpndetection-io-database-api-openapi.yml
- filename: vpndetection-io-entitlement-api-openapi.yml
  format: yaml
  label: VPNDetection Entitlement API
  slug: vpndetection-io-entitlement-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vpndetection-io/openapi/vpndetection-io-entitlement-api-openapi.yml
- filename: vpndetection-io-lookup-api-openapi.yml
  format: yaml
  label: VPNDetection Lookup API
  slug: vpndetection-io-lookup-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vpndetection-io/openapi/vpndetection-io-lookup-api-openapi.yml
- filename: vpndetection-io-organization-api-openapi.yml
  format: yaml
  label: VPNDetection Organization API
  slug: vpndetection-io-organization-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vpndetection-io/openapi/vpndetection-io-organization-api-openapi.yml
auth_types: []
description: Authentication methods for VPNDetection API
kind: authentication
layout: security
mechanism_count: 4
method: searched
name: VPNDetection Authentication
name_suffix: Authentication
oauth_flows: []
overview: VPNDetection declares 4 security scheme(s) across its OpenAPI definitions.
provider_name: VPNDetection
provider_slug: vpndetection-io
scheme_count: 4
schemes:
- evidence: 'curl -H "Authorization: Bearer $VPNDETECTION_API_KEY" https://api.vpndetection.io/45.83.91.1'
  header: Authorization
  how_to_obtain: Create a key in the console (https://app.vpndetection.io) under API > Keys and use the displayed secret.
  location: header
  name: Authorization Bearer Header
  scopes:
  - ip.lookup
  - db.download
  type: apiKey
- evidence: 'curl -H "X-Api-Key: $VPNDETECTION_API_KEY"            https://api.vpndetection.io/45.83.91.1'
  header: X-Api-Key
  how_to_obtain: Create a key in the console (https://app.vpndetection.io) under API > Keys and use the displayed secret.
  location: header
  name: X-Api-Key Header
  scopes:
  - ip.lookup
  - db.download
  type: apiKey
- evidence: curl "https://api.vpndetection.io/45.83.91.1?apikey=$VPNDETECTION_API_KEY"
  how_to_obtain: Create a key in the console (https://app.vpndetection.io) under API > Keys and use the displayed secret.
  location: query
  name: apikey Query Parameter
  scopes:
  - ip.lookup
  - db.download
  type: apiKey
- authorize_url: https://api.vpndetection.io/api/authorization/oauthAuthorize
  evidence: 'Send the access token itself as `Authorization: Bearer $TOKEN`.'
  flows:
  - authorization_code
  - device_authorization
  - refresh_token
  header: Authorization
  how_to_obtain: Obtain a token from the VPNDetection authorization server using either the Authorization Code with PKCE flow or the Device Authorization flow as described in the docs.
  location: header
  name: OAuth Bearer Token
  scopes:
  - account.read
  - org.read
  - apikeys.read
  - apikeys.manage
  - apikeys.reveal
  - apikeys.use
  - billing.read
  type: http-bearer
slug: vpndetection-io-authentication
source_filename: vpndetection-io-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.vpndetection.io/api/auth.mdx
source_yaml: "generated: '2026-11-26'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.vpndetection.io/api/auth.mdx\nsources:\n- https://docs.vpndetection.io/api/auth.mdx\n- https://docs.vpndetection.io/api/api-keys/accountListApikeys.mdx\n- https://docs.vpndetection.io/api/api-keys/accountCreateApikey.mdx\n- https://docs.vpndetection.io/api/api-keys/accountRotateApikey.mdx\ndescription: Authentication methods for VPNDetection API\nschemes:\n- type: apiKey\n  name: Authorization Bearer Header\n  evidence: 'curl -H \"Authorization: Bearer $VPNDETECTION_API_KEY\" https://api.vpndetection.io/45.83.91.1'\n  location: header\n  header: Authorization\n  scopes:\n  - ip.lookup\n  - db.download\n  how_to_obtain: Create a key in the console (https://app.vpndetection.io) under API > Keys and use the displayed secret.\n- type: apiKey\n  name: X-Api-Key Header\n  evidence: 'curl -H \"X-Api-Key: $VPNDETECTION_API_KEY\"            https://api.vpndetection.io/45.83.91.1'\n\
  \  location: header\n  header: X-Api-Key\n  scopes:\n  - ip.lookup\n  - db.download\n  how_to_obtain: Create a key in the console (https://app.vpndetection.io) under API > Keys and use the displayed secret.\n- type: apiKey\n  name: apikey Query Parameter\n  evidence: curl \"https://api.vpndetection.io/45.83.91.1?apikey=$VPNDETECTION_API_KEY\"\n  location: query\n  scopes:\n  - ip.lookup\n  - db.download\n  how_to_obtain: Create a key in the console (https://app.vpndetection.io) under API > Keys and use the displayed secret.\n- type: http-bearer\n  name: OAuth Bearer Token\n  evidence: 'Send the access token itself as `Authorization: Bearer $TOKEN`.'\n  location: header\n  header: Authorization\n  flows:\n  - authorization_code\n  - device_authorization\n  - refresh_token\n  authorize_url: https://api.vpndetection.io/api/authorization/oauthAuthorize\n  scopes:\n  - account.read\n  - org.read\n  - apikeys.read\n  - apikeys.manage\n  - apikeys.reveal\n  - apikeys.use\n  - billing.read\n \
  \ how_to_obtain: Obtain a token from the VPNDetection authorization server using either the Authorization Code with PKCE flow or the Device Authorization\n    flow as described in the docs.\ndocs: https://docs.vpndetection.io/api/auth.mdx\nnote: 2 extracted row(s) were dropped because their quote was not on the page.\n"
source_yaml_url: https://artifacts.apis.io/vpndetection-io/authentication/vpndetection-io-authentication.yml
summary_line: 4 schemes
tags:
- VPN
- IP
- Security
- Data
- Detection
---
