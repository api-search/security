---
anonymous_access: false
api_key_in: []
api_specs:
- filename: post-mesh-com-analytics-api-openapi.yml
  format: yaml
  label: 株式会社キャリースルー Analytics API
  slug: post-mesh-com-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/post-mesh-com/openapi/post-mesh-com-analytics-api-openapi.yml
- filename: post-mesh-com-connections-api-openapi.yml
  format: yaml
  label: 株式会社キャリースルー Connections API
  slug: post-mesh-com-connections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/post-mesh-com/openapi/post-mesh-com-connections-api-openapi.yml
- filename: post-mesh-com-media-api-openapi.yml
  format: yaml
  label: 株式会社キャリースルー Media API
  slug: post-mesh-com-media-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/post-mesh-com/openapi/post-mesh-com-media-api-openapi.yml
- filename: post-mesh-com-posts-api-openapi.yml
  format: yaml
  label: 株式会社キャリースルー Posts API
  slug: post-mesh-com-posts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/post-mesh-com/openapi/post-mesh-com-posts-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: 株式会社キャリースルー Authentication
name_suffix: Authentication
oauth_flows: []
overview: 株式会社キャリースルー secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: 株式会社キャリースルー
provider_slug: post-mesh-com
scheme_count: 1
schemes:
- description: 'API キーを Bearer トークンとして送ります。API キーはポストメッシュダッシュボードの「API キー」画面から発行できます。


    ```

    Authorization: Bearer YOUR_API_KEY

    ```'
  name: apiKey
  scheme: bearer
  sources:
  - openapi/post-mesh-com-openapi.json
  type: http
slug: post-mesh-com-authentication
source_filename: post-mesh-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-21'\nmethod: derived\nsource: openapi/post-mesh-com-openapi.json\nsummary:\n  types:\n  - http\nschemes:\n- name: apiKey\n  type: http\n  scheme: bearer\n  description: |-\n    API キーを Bearer トークンとして送ります。API キーはポストメッシュダッシュボードの「API キー」画面から発行できます。\n\n    ```\n    Authorization: Bearer YOUR_API_KEY\n    ```\n  sources:\n  - openapi/post-mesh-com-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/post-mesh-com/authentication/post-mesh-com-authentication.yml
summary_line: http · 1 scheme
tags:
- SNS
- Artificial Intelligence
---
