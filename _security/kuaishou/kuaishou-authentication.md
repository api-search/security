---
anonymous_access: false
api_key_in: []
api_specs:
- filename: kuaishou-openapi-generated.yml
  format: yaml
  label: Kuaishou API
  slug: kuaishou-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kuaishou/openapi/_ae-authored/kuaishou-openapi-generated.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 4
method: searched
name: Kuaishou Authentication
name_suffix: Authentication
oauth_flows: []
overview: Kuaishou declares 6 security scheme(s) across its OpenAPI definitions.
provider_name: Kuaishou
provider_slug: kuaishou
scheme_count: 6
schemes:
- api: kuaishou:open-platform
  authorization_url: https://open.kuaishou.com/oauth2/authorize
  credentials: app_id + app_secret (issued when the app is approved on the Open Platform)
  evidence:
    authorization_endpoint_behaviour: Returns the Kuaishou Open Platform authorization / login interface, consistent with an OAuth 2.0 authorization-code front channel.
    authorization_endpoint_content_type: text/html
    authorization_endpoint_status: 200
    token_endpoint_content_type: application/json;charset=UTF-8
    token_endpoint_note: The token endpoint answers an unparameterised request with the OAuth 2.0 `invalid_request` error identifier wrapped in Kuaishou's own result/error_msg envelope.
    token_endpoint_status: 200
    token_endpoint_unparameterised_response: '{"result":100200100,"error":"invalid_request","error_msg":"请求参数错误，请检查参数是否合法"}'
  flow: authorization_code
  id: kuaishou_oauth2_user
  scopes_documented: false
  scopes_source: null
  token_url: https://open.kuaishou.com/oauth2/access_token
  type: oauth2
- api: kuaishou:open-platform
  content_type: application/x-www-form-urlencoded
  detail: 'Kuaishou''s own words: "单体小程序获取access_token，该授权方式使用 OAuth2 的 client credentials 模式， 即向开发者授权非用户资源" — standalone mini programs use client_credentials to obtain non-user resources.'
  docs: https://open.kuaishou.com/docs/develop/IndustrySolutions/introduction/miniprogram/getAccessToken.html
  flow: client_credentials
  http_methods:
  - POST
  - GET
  id: kuaishou_oauth2_client_credentials
  method: searched
  parameters:
  - description: mini program id
    name: app_id
    required: true
    type: string
  - description: the secret issued when the mini program was registered
    name: app_secret
    required: true
    type: string
  - name: grant_type
    required: true
    type: string
    value: client_credentials
  response_shape:
    access_token: bearer token used to reach privileged resources
    expires_in: seconds until expiry (documented example 23435, roughly 6.5 hours)
    result: 1 on success
    token_type: bearer
  token_url: https://open.kuaishou.com/oauth2/access_token
  type: oauth2
- api: kuaishou:open-platform
  content_type: application/x-www-form-urlencoded
  detail: The mini-program login exchange. Not an OAuth flow — a proprietary code-for-session exchange that returns a symmetric session_key.
  docs: https://open.kuaishou.com/docs/develop/server/code2Session.html
  http_method: POST
  id: kuaishou_mp_code2session
  method: searched
  parameters:
  - description: the code returned by the client-side ks.login call; valid for 10 minutes
    name: js_code
    required: true
  - name: app_id
    required: true
  - name: app_secret
    required: true
  response_shape:
    open_id: user id scoped to the mini program; consistent across mini programs owned by the same developer subject (identified by unified social credit code)
    result: 1 on success
    session_key: session key, valid for 24 hours
  token_url: https://open.kuaishou.com/oauth2/mp/code2session
  type: session-exchange
- api: kuaishou:kling-ai
  bearer_format: JWT
  detail: 'The Kling REST API is authenticated with a JWT the caller signs itself from an Access Key ID and Access Key Secret issued in the developer console, sent as Authorization: Bearer <token>. The provider''s llms.txt describes it as "RESTful API with JWT-based authentication (AccessKey + SecretKey)".'
  evidence:
    body: '{"code":1001,"message":"Authorization is empty","request_id":"<uuid>"}'
    fetched: '2026-08-12'
    http_status: 401
    probe: POST https://api-singapore.klingai.com/v1/videos/text2video with no Authorization header
  id: kling_rest_jwt
  scheme: bearer
  signing_algorithm: unverified
  signing_note: The JWT header/payload/signature construction is documented inside https://kling.ai/document-api, a JavaScript single-page application that could not be harvested. The algorithm is NOT asserted here.
  type: http
- api: kuaishou:kling-ai
  authorization_url: https://kling.ai/auth/authorize
  code_challenge_methods:
  - S256
  detail: scopes/kuaishou-scopes.yml
  discovery:
    authorization_server_metadata: https://kling.ai/.well-known/oauth-authorization-server/auth
    fetched: '2026-08-12'
    protected_resource_metadata: https://kling.ai/.well-known/oauth-protected-resource
    spec: RFC 9728 + RFC 8414
    status: 200
  evidence:
    challenge: 'POST https://kling.ai/mcp -> HTTP 401 with WWW-Authenticate: Bearer resource_metadata=https://kling.ai/.well-known/oauth-protected-resource/mcp'
  flow: authorization_code
  grant_types:
  - authorization_code
  - refresh_token
  id: kling_mcp_oauth
  id_token_signing_alg_values:
  - RS256
  issuer: https://kling.ai/auth
  jwks_uri: https://kling.ai/auth/.well-known/jwks.json
  method: probed
  profile: OAuth 2.1 style — PKCE required, public client, dynamic client registration
  protected_resource: https://kling.ai/mcp
  registration_url: https://kling.ai/auth/register
  response_types:
  - code
  revocation_url: https://kling.ai/auth/revoke
  scopes:
  - generation.create
  - generation.read
  - account.credit.read
  subject_types:
  - public
  token_endpoint_auth_methods:
  - none
  token_url: https://kling.ai/auth/token
  type: oauth2
- api: kuaishou:kwai-for-business
  evidence:
    note: The host routes /rest/n/mapi/* through a JSON application server, but no authorization or token endpoint could be confirmed without an approved Kwai for Business advertiser account. No scheme is asserted.
    probe_content_type: application/json;charset=UTF-8
    probe_response: '{"timestamp":"...","status":404,"error":"Not Found","message":"No message available", "path":"/rest/n/mapi/..."}'
    probe_status: 404
  id: kwai_business_unverified
  type: unverified
slug: kuaishou-authentication
source_filename: kuaishou-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-08-12'\nmethod: searched\nsource: https://open.kuaishou.com/oauth2/authorize (HTTP 200), https://open.kuaishou.com/oauth2/access_token (HTTP\n  200, JSON), probed 2026-07-19; https://open.kuaishou.com/docs/develop/IndustrySolutions/introduction/miniprogram/getAccessToken.html\n  and https://open.kuaishou.com/docs/develop/server/code2Session.html and https://open.kuaishou.com/docs/develop/functionAccessGuide/thirdPartyLogin.html\n  (all HTTP 200, server-rendered, fetched 2026-08-12); https://kling.ai/.well-known/oauth-protected-resource and\n  https://kling.ai/.well-known/oauth-authorization-server/auth (both HTTP 200, fetched 2026-08-12); https://api-singapore.klingai.com/v1/videos/text2video\n  (HTTP 401, fetched 2026-08-12)\nnotes: 'Round 1 could only describe the Open Platform''s front channel from the wire. This round adds the provider''s\n  own server-side documentation for both Open Platform token flows, and adds a third API surface — Kling AI — whose\n\
  \  authorization posture is the strongest of the three by a wide margin: it publishes RFC 9728 and RFC 8414 metadata,\n  supports PKCE S256 and dynamic client registration, and scopes its MCP server explicitly.'\napis:\n- api: kuaishou:open-platform\n  base_url: https://open.kuaishou.com/openapi\n  schemes:\n  - id: kuaishou_oauth2_user\n    type: oauth2\n    flow: authorization_code\n    authorization_url: https://open.kuaishou.com/oauth2/authorize\n    token_url: https://open.kuaishou.com/oauth2/access_token\n    credentials: app_id + app_secret (issued when the app is approved on the Open Platform)\n    evidence: &id001\n      authorization_endpoint_status: 200\n      authorization_endpoint_content_type: text/html\n      authorization_endpoint_behaviour: Returns the Kuaishou Open Platform authorization / login interface, consistent\n        with an OAuth 2.0 authorization-code front channel.\n      token_endpoint_status: 200\n      token_endpoint_content_type: application/json;charset=UTF-8\n\
  \      token_endpoint_unparameterised_response: '{\"result\":100200100,\"error\":\"invalid_request\",\"error_msg\":\"请求参数错误，请检查参数是否合法\"}'\n      token_endpoint_note: The token endpoint answers an unparameterised request with the OAuth 2.0 `invalid_request`\n        error identifier wrapped in Kuaishou's own result/error_msg envelope.\n    scopes_documented: false\n    scopes_source: null\n  - id: kuaishou_oauth2_client_credentials\n    type: oauth2\n    flow: client_credentials\n    token_url: https://open.kuaishou.com/oauth2/access_token\n    http_methods: &id002\n    - POST\n    - GET\n    content_type: application/x-www-form-urlencoded\n    parameters: &id003\n    - name: app_id\n      required: true\n      type: string\n      description: mini program id\n    - name: app_secret\n      required: true\n      type: string\n      description: the secret issued when the mini program was registered\n    - name: grant_type\n      required: true\n      type: string\n      value: client_credentials\n\
  \    response_shape: &id004\n      result: 1 on success\n      access_token: bearer token used to reach privileged resources\n      expires_in: seconds until expiry (documented example 23435, roughly 6.5 hours)\n      token_type: bearer\n    detail: 'Kuaishou''s own words: \"单体小程序获取access_token，该授权方式使用 OAuth2 的 client credentials 模式， 即向开发者授权非用户资源\" —\n      standalone mini programs use client_credentials to obtain non-user resources.'\n    docs: https://open.kuaishou.com/docs/develop/IndustrySolutions/introduction/miniprogram/getAccessToken.html\n    method: searched\n  - id: kuaishou_mp_code2session\n    type: session-exchange\n    token_url: https://open.kuaishou.com/oauth2/mp/code2session\n    http_method: POST\n    content_type: application/x-www-form-urlencoded\n    parameters: &id005\n    - name: js_code\n      required: true\n      description: the code returned by the client-side ks.login call; valid for 10 minutes\n    - name: app_id\n      required: true\n    - name: app_secret\n\
  \      required: true\n    response_shape: &id006\n      result: 1 on success\n      session_key: session key, valid for 24 hours\n      open_id: user id scoped to the mini program; consistent across mini programs owned by the same developer subject\n        (identified by unified social credit code)\n    detail: The mini-program login exchange. Not an OAuth flow — a proprietary code-for-session exchange that returns\n      a symmetric session_key.\n    docs: https://open.kuaishou.com/docs/develop/server/code2Session.html\n    method: searched\n  payload_protection:\n    scheme: AES-128-CBC + SHA-1 signature\n    detail: Sensitive open-API payloads are returned encrypted. Decryption uses AES-128-CBC with PKCS#5 padding;\n      the key is Base64_Decode(session_key) (16 bytes) and the IV is Base64_Decode(iv) returned alongside the data.\n      Integrity is checked with sha1ToHex(rawData + sessionKey) == signature.\n    docs: https://open.kuaishou.com/docs/develop/functionAccessGuide/thirdPartyLogin.html\n\
  \    note: SHA-1 for signature verification is a dated choice; it is recorded here as published, not endorsed.\n  request_signing:\n    scheme: sign parameter\n    detail: Payment-family operations require a `sign` request parameter; a bad signature returns result 10000606\n      (\"接口参数签名错误\"). The signing algorithm document sits inside the registered-developer area and was not retrieved.\n  additional_credential:\n    name: code upload private key\n    used_by: ks-miniprogram-ci\n    detail: A separate private key downloaded from the developer platform authorizes code preview and upload, optionally\n      restricted by an IP allowlist. Kuaishou states the key is not stored in plaintext on the platform and must\n      be reset if lost.\n    docs: https://open.kuaishou.com/docs/develop/developerTools/miniprogram-ci.html\n- api: kuaishou:kling-ai\n  base_url: https://api-singapore.klingai.com\n  alternate_base_url: https://api-beijing.klingai.com\n  schemes:\n  - id: kling_rest_jwt\n  \
  \  type: http\n    scheme: bearer\n    bearer_format: JWT\n    detail: 'The Kling REST API is authenticated with a JWT the caller signs itself from an Access Key ID and Access\n      Key Secret issued in the developer console, sent as Authorization: Bearer <token>. The provider''s llms.txt\n      describes it as \"RESTful API with JWT-based authentication (AccessKey + SecretKey)\".'\n    evidence: &id007\n      probe: POST https://api-singapore.klingai.com/v1/videos/text2video with no Authorization header\n      http_status: 401\n      body: '{\"code\":1001,\"message\":\"Authorization is empty\",\"request_id\":\"<uuid>\"}'\n      fetched: '2026-08-12'\n    signing_algorithm: unverified\n    signing_note: The JWT header/payload/signature construction is documented inside https://kling.ai/document-api,\n      a JavaScript single-page application that could not be harvested. The algorithm is NOT asserted here.\n  - id: kling_mcp_oauth\n    type: oauth2\n    flow: authorization_code\n    profile:\
  \ OAuth 2.1 style — PKCE required, public client, dynamic client registration\n    issuer: https://kling.ai/auth\n    authorization_url: https://kling.ai/auth/authorize\n    token_url: https://kling.ai/auth/token\n    registration_url: https://kling.ai/auth/register\n    revocation_url: https://kling.ai/auth/revoke\n    jwks_uri: https://kling.ai/auth/.well-known/jwks.json\n    grant_types: &id008\n    - authorization_code\n    - refresh_token\n    response_types: &id009\n    - code\n    code_challenge_methods: &id010\n    - S256\n    token_endpoint_auth_methods: &id011\n    - none\n    id_token_signing_alg_values: &id012\n    - RS256\n    subject_types: &id013\n    - public\n    scopes: &id014\n    - generation.create\n    - generation.read\n    - account.credit.read\n    protected_resource: https://kling.ai/mcp\n    discovery: &id015\n      protected_resource_metadata: https://kling.ai/.well-known/oauth-protected-resource\n      authorization_server_metadata: https://kling.ai/.well-known/oauth-authorization-server/auth\n\
  \      spec: RFC 9728 + RFC 8414\n      status: 200\n      fetched: '2026-08-12'\n    evidence: &id016\n      challenge: 'POST https://kling.ai/mcp -> HTTP 401 with WWW-Authenticate: Bearer resource_metadata=https://kling.ai/.well-known/oauth-protected-resource/mcp'\n    detail: scopes/kuaishou-scopes.yml\n    method: probed\n- api: kuaishou:kwai-for-business\n  base_url: https://developers.kwai.com/rest/n/mapi\n  schemes:\n  - id: kwai_business_unverified\n    type: unverified\n    evidence: &id017\n      probe_status: 404\n      probe_content_type: application/json;charset=UTF-8\n      probe_response: '{\"timestamp\":\"...\",\"status\":404,\"error\":\"Not Found\",\"message\":\"No message available\", \"path\":\"/rest/n/mapi/...\"}'\n      note: The host routes /rest/n/mapi/* through a JSON application server, but no authorization or token endpoint\n        could be confirmed without an approved Kwai for Business advertiser account. No scheme is asserted.\ngaps:\n- No /.well-known/openid-configuration\
  \ or /.well-known/oauth-authorization-server document is published on any Kuaishou\n  or Kwai host (all requests are absorbed by the SPA catch-all; see well-known/kuaishou-well-known.yml). kling.ai\n  is the exception and serves both RFC 9728 and RFC 8414 metadata.\n- No public OAuth scope / permission reference exists for the Kuaishou Open Platform; the only scopes recorded anywhere\n  in this repo are the three Kling AI MCP scopes read from the provider's own metadata.\n- The Kling JWT signing algorithm and claim set are documented only inside a JavaScript-rendered docs site and are\n  therefore not recorded.\n- Kuaishou's payment-family request signing algorithm is behind developer registration.\nschemes:\n- id: kuaishou_oauth2_user\n  type: oauth2\n  flow: authorization_code\n  authorization_url: https://open.kuaishou.com/oauth2/authorize\n  token_url: https://open.kuaishou.com/oauth2/access_token\n  credentials: app_id + app_secret (issued when the app is approved on the Open Platform)\n\
  \  evidence: *id001\n  scopes_documented: false\n  scopes_source: null\n  api: kuaishou:open-platform\n- id: kuaishou_oauth2_client_credentials\n  type: oauth2\n  flow: client_credentials\n  token_url: https://open.kuaishou.com/oauth2/access_token\n  http_methods: *id002\n  content_type: application/x-www-form-urlencoded\n  parameters: *id003\n  response_shape: *id004\n  detail: 'Kuaishou''s own words: \"单体小程序获取access_token，该授权方式使用 OAuth2 的 client credentials 模式， 即向开发者授权非用户资源\" — standalone\n    mini programs use client_credentials to obtain non-user resources.'\n  docs: https://open.kuaishou.com/docs/develop/IndustrySolutions/introduction/miniprogram/getAccessToken.html\n  method: searched\n  api: kuaishou:open-platform\n- id: kuaishou_mp_code2session\n  type: session-exchange\n  token_url: https://open.kuaishou.com/oauth2/mp/code2session\n  http_method: POST\n  content_type: application/x-www-form-urlencoded\n  parameters: *id005\n  response_shape: *id006\n  detail: The mini-program\
  \ login exchange. Not an OAuth flow — a proprietary code-for-session exchange that returns\n    a symmetric session_key.\n  docs: https://open.kuaishou.com/docs/develop/server/code2Session.html\n  method: searched\n  api: kuaishou:open-platform\n- id: kling_rest_jwt\n  type: http\n  scheme: bearer\n  bearer_format: JWT\n  detail: 'The Kling REST API is authenticated with a JWT the caller signs itself from an Access Key ID and Access\n    Key Secret issued in the developer console, sent as Authorization: Bearer <token>. The provider''s llms.txt\n    describes it as \"RESTful API with JWT-based authentication (AccessKey + SecretKey)\".'\n  evidence: *id007\n  signing_algorithm: unverified\n  signing_note: The JWT header/payload/signature construction is documented inside https://kling.ai/document-api,\n    a JavaScript single-page application that could not be harvested. The algorithm is NOT asserted here.\n  api: kuaishou:kling-ai\n- id: kling_mcp_oauth\n  type: oauth2\n  flow: authorization_code\n\
  \  profile: OAuth 2.1 style — PKCE required, public client, dynamic client registration\n  issuer: https://kling.ai/auth\n  authorization_url: https://kling.ai/auth/authorize\n  token_url: https://kling.ai/auth/token\n  registration_url: https://kling.ai/auth/register\n  revocation_url: https://kling.ai/auth/revoke\n  jwks_uri: https://kling.ai/auth/.well-known/jwks.json\n  grant_types: *id008\n  response_types: *id009\n  code_challenge_methods: *id010\n  token_endpoint_auth_methods: *id011\n  id_token_signing_alg_values: *id012\n  subject_types: *id013\n  scopes: *id014\n  protected_resource: https://kling.ai/mcp\n  discovery: *id015\n  evidence: *id016\n  detail: scopes/kuaishou-scopes.yml\n  method: probed\n  api: kuaishou:kling-ai\n- id: kwai_business_unverified\n  type: unverified\n  evidence: *id017\n  api: kuaishou:kwai-for-business\n"
source_yaml_url: https://artifacts.apis.io/kuaishou/authentication/kuaishou-authentication.yml
summary_line: 6 schemes
tags:
- Company
- Consumer
- Social
- Video
- Short Video
- Live Streaming
- Advertising
- Marketing
- Social Media
- Content
- China
- Artificial Intelligence
- Generative AI
- Machine Learning
- MCP
---
