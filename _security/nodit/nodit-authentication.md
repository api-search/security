---
anonymous_access: false
api_key_in: []
api_specs:
- filename: nodit-openapi-generated.yml
  format: yaml
  label: Nodit API
  slug: nodit-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nodit/openapi/_ae-authored/nodit-openapi-generated.yml
auth_types: []
description: Nodit uses API Keys for authentication. The key can be sent either in the request header or embedded in the URL path.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Nodit Authentication
name_suffix: Authentication
oauth_flows: []
overview: Nodit declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Nodit
provider_slug: nodit
scheme_count: 2
schemes:
- evidence: 요청 헤더의 `X-API-KEY` 필드에 API Key를 입력하는 방식으로, 모든 API에서 사용할 수 있는 기본 인증 방식입니다.
  header: X-API-KEY
  how_to_obtain: 온보딩을 완료하면 프로젝트와 함께 API Key가 자동으로 생성됩니다. Nodit 콘솔의 **Overview** 페이지에서 발급된 API Key를 확인할 수 있습니다.
  location: header
  name: API Key
  type: apiKey
- evidence: 엔드포인트 URL 경로에 API Key를 직접 포함하는 방식으로, RPC API에서만 사용할 수 있습니다.
  how_to_obtain: 온보딩을 완료하면 프로젝트와 함께 API Key가 자동으로 생성됩니다. Nodit 콘솔의 **Overview** 페이지에서 발급된 API Key를 확인할 수 있습니다.
  location: path
  name: API Key
  type: apiKey
slug: nodit-authentication
source_filename: nodit-authentication.yml
source_heading: Authentication Profile
source_url: https://developer.nodit.io/data/data-api/api-key.md
source_yaml: "generated: '2026-12-15'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://developer.nodit.io/data/data-api/api-key.md\nsources:\n- https://developer.nodit.io/data/data-api/api-key.md\n- https://developer.nodit.io/chains/aptos/indexer-api/get-nfts-by-token-id.md\n- https://developer.nodit.io/chains/aptos/indexer-api/get-nft-owners-by-token-id.md\n- https://developer.nodit.io/chains/aptos/indexer-api/get-nft-transfers-by-token-id.md\ndescription: Nodit uses API Keys for authentication. The key can be sent either in the request header or embedded in the URL path.\nschemes:\n- type: apiKey\n  name: API Key\n  evidence: 요청 헤더의 `X-API-KEY` 필드에 API Key를 입력하는 방식으로, 모든 API에서 사용할 수 있는 기본 인증 방식입니다.\n  location: header\n  header: X-API-KEY\n  how_to_obtain: 온보딩을 완료하면 프로젝트와 함께 API Key가 자동으로 생성됩니다. Nodit 콘솔의 **Overview** 페이지에서 발급된 API Key를 확인할 수 있습니다.\n- type: apiKey\n  name: API Key\n  evidence: 엔드포인트 URL 경로에 API Key를 직접 포함하는 방식으로, RPC API에서만 사용할 수 있습니다.\n\
  \  location: path\n  how_to_obtain: 온보딩을 완료하면 프로젝트와 함께 API Key가 자동으로 생성됩니다. Nodit 콘솔의 **Overview** 페이지에서 발급된 API Key를 확인할 수 있습니다.\nnote: Both header and path methods must not be used together; doing so returns a `401 Unauthorized` error.\ndocs: https://developer.nodit.io/data/data-api/api-key.md\n"
source_yaml_url: https://artifacts.apis.io/nodit/authentication/nodit-authentication.yml
summary_line: 2 schemes
tags:
- Blockchain
- Infrastructure
- Data
- Artificial Intelligence
- Institutional
---
