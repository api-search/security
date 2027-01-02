---
anonymous_access: false
api_key_in: []
api_specs:
- filename: tongji-ai-services-api-openapi.yml
  format: yaml
  label: Tongji University AI Services API
  slug: tongji-ai-services-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tongji/openapi/tongji-ai-services-api-openapi.yml
- filename: tongji-assets-and-procurement-api-openapi.yml
  format: yaml
  label: Tongji University Assets and Procurement API
  slug: tongji-assets-and-procurement-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tongji/openapi/tongji-assets-and-procurement-api-openapi.yml
- filename: tongji-education-data-verification-api-openapi.yml
  format: yaml
  label: Tongji University Education Data Verification API
  slug: tongji-education-data-verification-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tongji/openapi/tongji-education-data-verification-api-openapi.yml
- filename: tongji-library-api-openapi.yml
  format: yaml
  label: Tongji University Library API
  slug: tongji-library-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tongji/openapi/tongji-library-api-openapi.yml
- filename: tongji-reference-metadata-api-openapi.yml
  format: yaml
  label: Tongji University Reference Metadata API
  slug: tongji-reference-metadata-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tongji/openapi/tongji-reference-metadata-api-openapi.yml
- filename: tongji-research-api-openapi.yml
  format: yaml
  label: Tongji University Research API
  slug: tongji-research-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tongji/openapi/tongji-research-api-openapi.yml
auth_types: []
description: Authentication methods as published on Tongji University Open Platform documentation
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Tongji University Authentication
name_suffix: Authentication
oauth_flows: []
overview: Tongji University declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Tongji University
provider_slug: tongji
scheme_count: 2
schemes:
- evidence: 描述：OAuth2 客户端模式进行授权 请求方法：POST 请求地址： https://api.tongji.edu.cn/v1/token
  flows:
  - client_credentials
  how_to_obtain: Provide the assigned client_id and client_secret in the POST body (application/x-www-form-urlencoded) with grant_type=client_credentials.
  name: Tongji Open Platform – Client Credentials
  token_url: https://api.tongji.edu.cn/v1/token
  type: oauth2
- authorize_url: https://api.tongji.edu.cn/keycloak/realms/OpenPlatform/protocol/openid-connect/auth
  evidence: 授权码模式（Authorization code） 描述：OAuth2 授权码模式进行授权
  flows:
  - authorization_code
  how_to_obtain: Redirect the user to the authorize_url with required query parameters (client_id, redirect_uri, response_type=code, etc.) to obtain an authorization code, then exchange the code for a token at the token_url using grant_type=authorization_code.
  name: Tongji Open Platform – Authorization Code
  scopes:
  - openid
  - profile
  - email
  token_url: https://api.tongji.edu.cn/v1/token
  type: oauth2
slug: tongji-authentication
source_filename: tongji-authentication.yml
source_heading: Authentication Profile
source_url: https://api.tongji.edu.cn/docs/intro/develop/authentication
source_yaml: "generated: '2026-12-21'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://api.tongji.edu.cn/docs/intro/develop/authentication\nsources:\n- https://api.tongji.edu.cn/docs/intro/develop/authentication\n- https://api.tongji.edu.cn/docs/intro/develop/authentication_code\n- https://api.tongji.edu.cn/docs/interface/user/user_basic/v2_dc_sep_auth_all_address_info\n- https://api.tongji.edu.cn/docs/interface/user/user_certificate/v2_dc_sep_auth_card_no_info\ndescription: Authentication methods as published on Tongji University Open Platform documentation\nschemes:\n- type: oauth2\n  name: Tongji Open Platform – Client Credentials\n  evidence: 描述：OAuth2 客户端模式进行授权 请求方法：POST 请求地址： https://api.tongji.edu.cn/v1/token\n  flows:\n  - client_credentials\n  token_url: https://api.tongji.edu.cn/v1/token\n  how_to_obtain: Provide the assigned client_id and client_secret in the POST body (application/x-www-form-urlencoded) with grant_type=client_credentials.\n- type:\
  \ oauth2\n  name: Tongji Open Platform – Authorization Code\n  evidence: 授权码模式（Authorization code） 描述：OAuth2 授权码模式进行授权\n  flows:\n  - authorization_code\n  token_url: https://api.tongji.edu.cn/v1/token\n  authorize_url: https://api.tongji.edu.cn/keycloak/realms/OpenPlatform/protocol/openid-connect/auth\n  scopes:\n  - openid\n  - profile\n  - email\n  how_to_obtain: Redirect the user to the authorize_url with required query parameters (client_id, redirect_uri, response_type=code, etc.) to\n    obtain an authorization code, then exchange the code for a token at the token_url using grant_type=authorization_code.\nnote: All API calls require the access token to be sent in the HTTPS Authorization header as \"Bearer <token>\".\ndocs: https://api.tongji.edu.cn/docs/intro/develop/authentication\n"
source_yaml_url: https://artifacts.apis.io/tongji/authentication/tongji-authentication.yml
summary_line: 2 schemes
tags:
- University
- Higher Education
- Education
- China
- Shanghai
- Double First-Class
- Open Platform
- Campus Data
- Identity Federation
- Research Data
- Library
- Course Catalog
- Reference Data
---
