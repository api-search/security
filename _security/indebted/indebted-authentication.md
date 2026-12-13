---
anonymous_access: false
api_key_in: []
api_specs:
- filename: indebted-openapi-generated.yml
  format: yaml
  label: InDebted API
  slug: indebted-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/indebted/openapi/_ae-authored/indebted-openapi-generated.yml
auth_types: []
description: Authentication methods published by InDebted
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: InDebted Authentication
name_suffix: Authentication
oauth_flows: []
overview: InDebted declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: InDebted
provider_slug: indebted
scheme_count: 3
schemes:
- evidence: Transfer data securely via the SSH File Transfer Protocol (also Secure File Transfer Protocol, or SFTP).
  how_to_obtain: Generate an RSA key pair (ssh-keygen -t rsa -b 4096) and share the public key with InDebted; they will create an FTP account and provide a username.
  name: SSH key
  type: other
- evidence: When doing this, be sure to include the Authorization header with the Basic authentication scheme and the client_id and client_secret as the credentials.
  flows:
  - client_credentials
  header: Authorization
  how_to_obtain: client_id and client_secret are provided by Receive.
  location: header
  name: Client Credentials (token request)
  scopes:
  - default/Default
  token_url: https://api.receive-demo.com/v1/oauth2/token
  type: http-basic
- evidence: 'How to send the token: put the access_token in the Authorization header of each request as it is. Do not add a Bearer prefix, even though the response says "token_type": "Bearer" ; a prefixed token is rejected with 403.'
  header: Authorization
  how_to_obtain: Obtain the access_token from the token endpoint using the client credentials flow.
  location: header
  name: Bearer token (access token)
  scopes:
  - default/Default
  type: http-bearer
slug: indebted-authentication
source_filename: indebted-authentication.yml
source_heading: Authentication Profile
source_url: https://indebted-dev-docs.netlify.app/docs/getting_started/authentication/
source_yaml: "generated: '2026-12-04'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://indebted-dev-docs.netlify.app/docs/getting_started/authentication/\nsources:\n- https://indebted-dev-docs.netlify.app/docs/getting_started/authentication/\n- https://indebted-dev-docs.netlify.app/docs/receive/integration/use-cases/authentication-use-case/\n- https://docs.indebted.co/docs/getting_started/authentication/\n- https://indebted-dev-docs.netlify.app/docs/getting_started/collect-onboarding/\ndescription: Authentication methods published by InDebted\nschemes:\n- type: other\n  name: SSH key\n  evidence: Transfer data securely via the SSH File Transfer Protocol (also Secure File Transfer Protocol, or SFTP).\n  how_to_obtain: Generate an RSA key pair (ssh-keygen -t rsa -b 4096) and share the public key with InDebted; they will create an FTP account\n    and provide a username.\n- type: http-basic\n  name: Client Credentials (token request)\n  evidence: When doing this,\
  \ be sure to include the Authorization header with the Basic authentication scheme and the client_id and client_secret\n    as the credentials.\n  location: header\n  header: Authorization\n  flows:\n  - client_credentials\n  token_url: https://api.receive-demo.com/v1/oauth2/token\n  scopes:\n  - default/Default\n  how_to_obtain: client_id and client_secret are provided by Receive.\n- type: http-bearer\n  name: Bearer token (access token)\n  evidence: 'How to send the token: put the access_token in the Authorization header of each request as it is. Do not add a Bearer prefix, even\n    though the response says \"token_type\": \"Bearer\" ; a prefixed token is rejected with 403.'\n  location: header\n  header: Authorization\n  scopes:\n  - default/Default\n  how_to_obtain: Obtain the access_token from the token endpoint using the client credentials flow.\ndocs: https://indebted-dev-docs.netlify.app/docs/getting_started/authentication/\n"
source_yaml_url: https://artifacts.apis.io/indebted/authentication/indebted-authentication.yml
summary_line: 3 schemes
tags:
- Collection
- AI-voice
- Omnichannel
- Compliance
---
