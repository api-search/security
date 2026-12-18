---
anonymous_access: false
api_key_in: []
api_specs:
- filename: elastifile-com-auth-api-openapi.yml
  format: yaml
  label: Elastifile Auth API
  slug: elastifile-com-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elastifile-com/openapi/elastifile-com-auth-api-openapi.yml
- filename: elastifile-com-projects-api-openapi.yml
  format: yaml
  label: Elastifile Projects API
  slug: elastifile-com-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elastifile-com/openapi/elastifile-com-projects-api-openapi.yml
- filename: elastifile-com-projects-project-events-api-openapi.yml
  format: yaml
  label: Elastifile Projects/<project>/events API
  slug: elastifile-com-projects-project-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elastifile-com/openapi/elastifile-com-projects-project-events-api-openapi.yml
- filename: elastifile-com-projects-project-instances-api-openapi.yml
  format: yaml
  label: Elastifile Projects/<project>/instances API
  slug: elastifile-com-projects-project-instances-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elastifile-com/openapi/elastifile-com-projects-project-instances-api-openapi.yml
- filename: elastifile-com-projects-project-operation-api-openapi.yml
  format: yaml
  label: Elastifile Projects/<project>/operation API
  slug: elastifile-com-projects-project-operation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elastifile-com/openapi/elastifile-com-projects-project-operation-api-openapi.yml
- filename: elastifile-com-projects-project-service-class-api-openapi.yml
  format: yaml
  label: Elastifile Projects/<project>/service Class API
  slug: elastifile-com-projects-project-service-class-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elastifile-com/openapi/elastifile-com-projects-project-service-class-api-openapi.yml
- filename: elastifile-com-projects-project-snapshots-api-openapi.yml
  format: yaml
  label: Elastifile Projects/<project>/snapshots API
  slug: elastifile-com-projects-project-snapshots-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elastifile-com/openapi/elastifile-com-projects-project-snapshots-api-openapi.yml
- filename: elastifile-com-regions-api-openapi.yml
  format: yaml
  label: Elastifile Regions API
  slug: elastifile-com-regions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elastifile-com/openapi/elastifile-com-regions-api-openapi.yml
auth_types:
- oauth2
- http-bearer-jwt
description: 'Per Elastifile''s own API README: "To authenticate a user, a client application must send a JSON Web Token (JWT) in the authorization header of the HTTP request to Elastifie Cloud File Service API service endpoint." The endpoint validates the JWT using the issuer''s public keys, caches public keys for five minutes, and caches validated JWTs for five minutes or until JWT expiry, whichever happens first. The Swagger 2.0 contract models this as four Google Cloud Endpoints oauth2 (implicit) securityDefinitions carrying x-google-issuer / x-google-jwks_uri (Google service-account and accounts.google.com issuers), with no scopes declared. Example code for generating the JWT is published at https://github.com/Elastifile/elastifileapis/tree/v1/efaas/jwt. The service is defunct (Google acquired Elastifile in 2019); this records what was published, not a live endpoint.'
kind: authentication
layout: security
mechanism_count: 5
method: searched
name: Elastifile Authentication
name_suffix: Authentication
oauth_flows:
- implicit
overview: Elastifile secures its APIs with oauth2 and http-bearer-jwt across 5 declared security schemes, as derived from its OpenAPI definitions. OAuth 2.0 is offered via the implicit flow(s).
provider_name: Elastifile
provider_slug: elastifile-com
scheme_count: 5
schemes:
- flows:
  - flow: implicit
    scopes: 0
  name: cloud-console-partner-local
  sources:
  - openapi/elastifile-com-efaas-v2-openapi.yml
  type: oauth2
  x-google-issuer: cloud-console-partner-local@metropolis-demo.iam.gserviceaccount.com
- flows:
  - flow: implicit
    scopes: 0
  name: cloud-console-partner
  sources:
  - openapi/elastifile-com-efaas-v2-openapi.yml
  type: oauth2
  x-google-issuer: cloud-console-partner@system.gserviceaccount.com
- flows:
  - flow: implicit
    scopes: 0
  name: cloud-console-partner-autopush
  sources:
  - openapi/elastifile-com-efaas-v2-openapi.yml
  type: oauth2
  x-google-issuer: cloud-console-partner-autopush@system.gserviceaccount.com
- flows:
  - flow: implicit
    scopes: 0
  name: google-id
  sources:
  - openapi/elastifile-com-efaas-v2-openapi.yml
  type: oauth2
  x-google-issuer: accounts.google.com
- bearerFormat: JWT
  name: bearer-jwt
  scheme: bearer
  sources:
  - https://github.com/elastifile/elastifileapis/blob/master/README.md
  type: http
slug: elastifile-com-authentication
source_filename: elastifile-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-15'\nmethod: searched\nsource: https://github.com/elastifile/elastifileapis/blob/master/README.md\ndocs: https://github.com/elastifile/elastifileapis/blob/master/README.md#auth\nsummary:\n  types:\n  - oauth2\n  - http-bearer-jwt\n  oauth2_flows:\n  - implicit\ndescription: >-\n  Per Elastifile's own API README: \"To authenticate a user, a client application must send a JSON Web\n  Token (JWT) in the authorization header of the HTTP request to Elastifie Cloud File Service API service\n  endpoint.\" The endpoint validates the JWT using the issuer's public keys, caches public keys for five\n  minutes, and caches validated JWTs for five minutes or until JWT expiry, whichever happens first.\n  The Swagger 2.0 contract models this as four Google Cloud Endpoints oauth2 (implicit) securityDefinitions\n  carrying x-google-issuer / x-google-jwks_uri (Google service-account and accounts.google.com issuers),\n  with no scopes declared. Example code for generating the\
  \ JWT is published at\n  https://github.com/Elastifile/elastifileapis/tree/v1/efaas/jwt. The service is defunct (Google acquired\n  Elastifile in 2019); this records what was published, not a live endpoint.\nheader: 'Authorization: Bearer ${TOKEN}'\ntoken_format: JWT\nkey_caching: public keys cached five minutes; validated JWTs cached five minutes or until expiry\nschemes:\n- name: cloud-console-partner-local\n  type: oauth2\n  flows: [{flow: implicit, scopes: 0}]\n  x-google-issuer: cloud-console-partner-local@metropolis-demo.iam.gserviceaccount.com\n  sources: [openapi/elastifile-com-efaas-v2-openapi.yml]\n- name: cloud-console-partner\n  type: oauth2\n  flows: [{flow: implicit, scopes: 0}]\n  x-google-issuer: cloud-console-partner@system.gserviceaccount.com\n  sources: [openapi/elastifile-com-efaas-v2-openapi.yml]\n- name: cloud-console-partner-autopush\n  type: oauth2\n  flows: [{flow: implicit, scopes: 0}]\n  x-google-issuer: cloud-console-partner-autopush@system.gserviceaccount.com\n\
  \  sources: [openapi/elastifile-com-efaas-v2-openapi.yml]\n- name: google-id\n  type: oauth2\n  flows: [{flow: implicit, scopes: 0}]\n  x-google-issuer: accounts.google.com\n  sources: [openapi/elastifile-com-efaas-v2-openapi.yml]\n- name: bearer-jwt\n  type: http\n  scheme: bearer\n  bearerFormat: JWT\n  sources: [https://github.com/elastifile/elastifileapis/blob/master/README.md]\n"
source_yaml_url: https://artifacts.apis.io/elastifile-com/authentication/elastifile-com-authentication.yml
summary_line: oauth2/http-bearer-jwt · 5 schemes
tags:
- Company
- Cloud Storage
- File Storage
- Enterprise Storage
- Acquired
- Google Cloud
---
