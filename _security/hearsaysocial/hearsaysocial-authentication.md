---
anonymous_access: false
api_key_in: []
auth_types: []
description: Authentication methods for Yext APIs as documented.
kind: authentication
layout: security
mechanism_count: 4
method: searched
name: Yext Authentication
name_suffix: Authentication
oauth_flows: []
overview: Yext declares 4 security scheme(s) across its OpenAPI definitions.
provider_name: Yext
provider_slug: hearsaysocial
scheme_count: 4
schemes:
- evidence: All requests must be authenticated using an app’s API key via the api_key query parameter.
  how_to_obtain: Obtain the API key from your Yext account.
  location: query
  name: api_key (query)
  type: apiKey
- evidence: Additionally, the API key can also be passed in as a header parameter named api-key.
  header: api-key
  how_to_obtain: Obtain the API key from your Yext account.
  location: header
  name: api-key (header)
  type: apiKey
- evidence: A secure access token (JWT) can also be used to authenticate requests using Bearer schema.
  header: Authorization
  how_to_obtain: Generate a JWT token as described in Yext documentation.
  location: header
  name: Secure Access Token (JWT)
  type: http-bearer
- evidence: OAuth and API key can be used to authenticate requests via the Authorization header.
  header: Authorization
  how_to_obtain: Obtain OAuth credentials from Yext.
  location: header
  name: OAuth
  type: oauth2
slug: hearsaysocial-authentication
source_filename: hearsaysocial-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.yext.com/docs/managementapis/introduction/overview-policies-and-conventions
source_yaml: "generated: '2026-12-03'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.yext.com/docs/managementapis/introduction/overview-policies-and-conventions\nsources:\n- https://docs.yext.com/docs/managementapis/introduction/overview-policies-and-conventions\n- https://docs.yext.com/docs/contentdeliveryapis/introduction/overview-policies-and-conventions\n- https://docs.yext.com/docs/eventsapis/introduction/overview-policies-and-conventions\n- https://docs.yext.com/docs/resources/pages/authentication-policy\ndescription: Authentication methods for Yext APIs as documented.\nschemes:\n- type: apiKey\n  name: api_key (query)\n  evidence: All requests must be authenticated using an app’s API key via the api_key query parameter.\n  location: query\n  how_to_obtain: Obtain the API key from your Yext account.\n- type: apiKey\n  name: api-key (header)\n  evidence: Additionally, the API key can also be passed in as a header parameter named api-key.\n  location:\
  \ header\n  header: api-key\n  how_to_obtain: Obtain the API key from your Yext account.\n- type: http-bearer\n  name: Secure Access Token (JWT)\n  evidence: A secure access token (JWT) can also be used to authenticate requests using Bearer schema.\n  location: header\n  header: Authorization\n  how_to_obtain: Generate a JWT token as described in Yext documentation.\n- type: oauth2\n  name: OAuth\n  evidence: OAuth and API key can be used to authenticate requests via the Authorization header.\n  location: header\n  header: Authorization\n  how_to_obtain: Obtain OAuth credentials from Yext.\ndocs: https://docs.yext.com/docs/managementapis/introduction/overview-policies-and-conventions\n"
source_yaml_url: https://artifacts.apis.io/hearsaysocial/authentication/hearsaysocial-authentication.yml
summary_line: 4 schemes
tags:
- Marketing
- Artificial Intelligence
- Enterprise
- Customer Engagement
- Platform
---
