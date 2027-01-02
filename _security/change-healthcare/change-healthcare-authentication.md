---
anonymous_access: false
api_key_in: []
api_specs:
- filename: overview
  format: yaml
  label: Change Healthcare Medical Network API
  slug: change-healthcare-api
  spec_type: Postman
  url: https://www.postman.com/changehealthcare-cdp-dev/workspace/change-healthcare-medical-network-apis/overview
auth_types: []
description: Change Healthcare Submitter API uses OAuth 2.0 client credentials flow to obtain a Bearer token.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Change Healthcare Authentication
name_suffix: Authentication
oauth_flows: []
overview: Change Healthcare declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Change Healthcare
provider_slug: change-healthcare
scheme_count: 1
schemes:
- evidence: The authentication request is a message containing your client id and secret to verify you are able to use Submitter API.
  flows:
  - client_credentials
  how_to_obtain: During the Implementation process, Optum provides you with your unique client ID, client secret, and Submitter ID.
  name: OAuth 2.0
  scopes:
  - broker-read-token
  - idp
  - openid
  - email
  - profile
  token_url: https://sandbox-apigw.optum.com/apip/auth/sntl/v1/token
  type: oauth2
slug: change-healthcare-authentication
source_filename: change-healthcare-authentication.yml
source_heading: Authentication Profile
source_url: https://developer.optum.com/pharmacysolutions/docs/submitter-security-and-authorization
source_yaml: "generated: '2026-12-14'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://developer.optum.com/pharmacysolutions/docs/submitter-security-and-authorization\nsources:\n- https://developer.optum.com/pharmacysolutions/docs/submitter-security-and-authorization\n- https://developer.optum.com/pharmacysolutions/reference/post_apip-auth-sntl-v1-token\n- https://developer.optum.com/apitools/reference/post_apip-auth-v2-token\n- https://developer.optum.com/apitools/reference/post_apip-auth-sntl-v1-token\ndescription: Change Healthcare Submitter API uses OAuth 2.0 client credentials flow to obtain a Bearer token.\nschemes:\n- type: oauth2\n  name: OAuth 2.0\n  evidence: The authentication request is a message containing your client id and secret to verify you are able to use Submitter API.\n  flows:\n  - client_credentials\n  token_url: https://sandbox-apigw.optum.com/apip/auth/sntl/v1/token\n  scopes:\n  - broker-read-token\n  - idp\n  - openid\n  - email\n\
  \  - profile\n  how_to_obtain: During the Implementation process, Optum provides you with your unique client ID, client secret, and Submitter ID.\nnote: 'Credentials are sent in the request body as application/x-www-form-urlencoded fields: client_id, client_secret, grant_type=client_credentials.'\ndocs: https://developer.optum.com/pharmacysolutions/docs/submitter-security-and-authorization\n"
source_yaml_url: https://artifacts.apis.io/change-healthcare/authentication/change-healthcare-authentication.yml
summary_line: 1 scheme
tags:
- Healthcare
- Technology
- Analytics
- EDI
- Claims
- Eligibility
- Clearinghouse
- Revenue Cycle Management
- Prior Authorization
---
