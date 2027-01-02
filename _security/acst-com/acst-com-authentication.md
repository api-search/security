---
anonymous_access: false
api_key_in: []
auth_types:
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: ACS Technologies Authentication
name_suffix: Authentication
oauth_flows: []
overview: ACS Technologies secures its APIs with oauth2 across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: ACS Technologies
provider_slug: acst-com
scheme_count: 1
schemes:
- description: MinistryPlatform acts as its own Security Token Service (STS). Access tokens are passed in the Authorization header of each request; authorization uses existing MinistryPlatform security roles.
  discovery_example: https://example.ministryplatform.com/ministryplatformapi/oauth/.well-known/openid-configuration
  discovery_url_template: https://{your platform domain}/ministryplatformapi/oauth/.well-known/openid-configuration
  flows:
  - name: clientCredentials
    note: Best choice for 99% of your application development. Credentials are created under Administration > API Clients (Client ID, Client Secret, Client User); permissions follow the security roles of the API Client's user.
  - name: implicit
    note: Allows applications to be developed entirely in client-side JavaScript; the access token belongs to the end-user.
  - name: authorizationCode
    note: Similar in end-user experience to Implicit Grant; redirects the user to the authorization server.
  - name: password
    note: Resource Owner flow; assumes the client application has (or can collect) the end user's credentials (not recommended).
  name: MinistryPlatform OAuth 2.0
  scopes_docs: https://help.acst.com/en/ministryplatform/developer-resources/developer-resources/swagger-ui
  type: oauth2
slug: acst-com-authentication
source_filename: acst-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "name: ACS Technologies authentication\ngenerated: '2026-12-30'\nmethod: searched\nsource: https://help.acst.com/en/ministryplatform/developer-resources/developer-resources/oauth-2.0\ndocs: https://help.acst.com/en/ministryplatform/developer-resources/developer-resources/oauth-2.0\napi: MinistryPlatform REST API\nschemes:\n- type: oauth2\n  name: MinistryPlatform OAuth 2.0\n  description: MinistryPlatform acts as its own Security Token Service (STS). Access tokens are passed in the Authorization header of each request; authorization uses existing MinistryPlatform security roles.\n  discovery_url_template: https://{your platform domain}/ministryplatformapi/oauth/.well-known/openid-configuration\n  discovery_example: https://example.ministryplatform.com/ministryplatformapi/oauth/.well-known/openid-configuration\n  flows:\n  - name: clientCredentials\n    note: Best choice for 99% of your application development. Credentials are created under Administration > API Clients (Client\
  \ ID, Client Secret, Client User); permissions follow the security roles of the API Client's user.\n  - name: implicit\n    note: Allows applications to be developed entirely in client-side JavaScript; the access token belongs to the end-user.\n  - name: authorizationCode\n    note: Similar in end-user experience to Implicit Grant; redirects the user to the authorization server.\n  - name: password\n    note: Resource Owner flow; assumes the client application has (or can collect) the end user's credentials (not recommended).\n  scopes_docs: https://help.acst.com/en/ministryplatform/developer-resources/developer-resources/swagger-ui\nnon_interactive: true\nnotes:\n- The legacy /ministryplatform/oauth/ path will no longer be supported once access to the Legacy version of the Platform is removed; the discovery URL above replaces it.\n- With client credentials, writes are attributed to the API client's user unless a user is given with the $User keyword on POST, PUT or DELETE calls (https://help.acst.com/en/ministryplatform/developer-resources/developer-resources/rest-api).\n\
  - MinistryPlatform can also consume external token providers such as Facebook or Google for login.\n"
source_yaml_url: https://artifacts.apis.io/acst-com/authentication/acst-com-authentication.yml
summary_line: oauth2 · 1 scheme
tags:
- Company
- Church Management
- Nonprofit
- Giving
- Accounting
- Faith-Based
- REST
- OAuth 2.0
---
