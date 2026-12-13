---
anonymous_access: false
api_key_in: []
api_specs:
- filename: intelepeer-4-openapi-generated.yml
  format: yaml
  label: IntelePeer API
  slug: intelepeer-4-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/intelepeer-4/openapi/_ae-authored/intelepeer-4-openapi-generated.yml
auth_types: []
description: Authentication methods described in IntelePeer documentation for API integrations.
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: IntelePeer Authentication
name_suffix: Authentication
oauth_flows: []
overview: IntelePeer declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: IntelePeer
provider_slug: intelepeer-4
scheme_count: 3
schemes:
- evidence: Basic Auth – Username – Your username associated with the external source. Password – Your password associated with the external source.
  header: Authorization
  how_to_obtain: Provided by the external source; entered in the External Web Call action inputs.
  location: header
  name: Basic Auth
  type: http-basic
- evidence: OAuth 2.0 – Grant Type * Currently, only "client credentials" is supported.
  flows:
  - client_credentials
  header: Authorization
  how_to_obtain: Enter the Client ID and Client Secret provided by the external source; token is obtained via the configured Token URL using POST.
  location: header
  name: OAuth 2.0
  type: oauth2
- evidence: Auth Token – The authentication token from your external source (e.g., database, tool, platform, etc.).
  header: Authorization
  how_to_obtain: Provided by the external source; entered in the Inbound API action inputs.
  location: header
  name: Auth Token
  type: apiKey
slug: intelepeer-4-authentication
source_filename: intelepeer-4-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.intelepeer.com/Atmosphere/Content/Getting-Started/IntelePeer-Customer-Portal-Quick-Start-Guide.htm
source_yaml: "generated: '2026-12-04'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.intelepeer.com/Atmosphere/Content/Getting-Started/IntelePeer-Customer-Portal-Quick-Start-Guide.htm\nsources:\n- https://docs.intelepeer.com/Atmosphere/Content/Getting-Started/IntelePeer-Customer-Portal-Quick-Start-Guide.htm\n- https://docs.intelepeer.com/Atmosphere/Content/AI-Studio/AI-Studio-Quick-Start-Guide.htm\n- https://docs.intelepeer.com/Atmosphere/Content/Atmosphere-Integrations/Integrations-Quick-Start-Guide.htm\n- https://docs.intelepeer.com/Atmosphere/Content/Smart-Communicator/Microsoft-Teams-Smart-Communicator-Quick-Start-Guide.htm\ndescription: Authentication methods described in IntelePeer documentation for API integrations.\nschemes:\n- type: http-basic\n  name: Basic Auth\n  evidence: Basic Auth – Username – Your username associated with the external source. Password – Your password associated with the external source.\n  location: header\n  header:\
  \ Authorization\n  how_to_obtain: Provided by the external source; entered in the External Web Call action inputs.\n- type: oauth2\n  name: OAuth 2.0\n  evidence: OAuth 2.0 – Grant Type * Currently, only \"client credentials\" is supported.\n  location: header\n  header: Authorization\n  flows:\n  - client_credentials\n  how_to_obtain: Enter the Client ID and Client Secret provided by the external source; token is obtained via the configured Token URL using POST.\n- type: apiKey\n  name: Auth Token\n  evidence: Auth Token – The authentication token from your external source (e.g., database, tool, platform, etc.).\n  location: header\n  header: Authorization\n  how_to_obtain: Provided by the external source; entered in the Inbound API action inputs.\ndocs: https://docs.intelepeer.com/Atmosphere/Content/Getting-Started/IntelePeer-Customer-Portal-Quick-Start-Guide.htm\n"
source_yaml_url: https://artifacts.apis.io/intelepeer-4/authentication/intelepeer-4-authentication.yml
summary_line: 3 schemes
tags:
- Company
- Communications
- Cloud
- Enterprise
---
