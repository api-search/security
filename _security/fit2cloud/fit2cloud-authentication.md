---
anonymous_access: false
api_key_in: []
auth_types: []
description: API Key authentication for 1Panel AI Gateway
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Fit2cloud Authentication
name_suffix: Authentication
oauth_flows: []
overview: Fit2cloud declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Fit2cloud
provider_slug: fit2cloud
scheme_count: 1
schemes:
- evidence: 每次业务应用请求模型时，必须在请求头里携带 API Key，网关才会放行。
  header: Authorization
  how_to_obtain: Create API Key via the API Keys page in the console; the full key is shown once upon creation.
  location: header
  name: Authorization
  type: http-bearer
slug: fit2cloud-authentication
source_filename: fit2cloud-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.fit2cloud.com/ai-gateway/end%E2%80%91user-manual/api-keys/
source_yaml: "generated: '2026-12-02'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.fit2cloud.com/ai-gateway/end%E2%80%91user-manual/api-keys/\nsources:\n- https://docs.fit2cloud.com/ai-gateway/end%E2%80%91user-manual/api-keys/\n- https://docs.fit2cloud.com/halo/developer-guide/plugin/extension-points/server/authentication-webfilter/\n- https://docs.fit2cloud.com/halo/developer-guide/plugin/extension-points/server/username-password-authentication-manager/\n- https://docs.fit2cloud.com/jumpserver/v3/guide/system/authentication/cas/\ndescription: API Key authentication for 1Panel AI Gateway\nschemes:\n- type: http-bearer\n  name: Authorization\n  evidence: 每次业务应用请求模型时，必须在请求头里携带 API Key，网关才会放行。\n  location: header\n  header: Authorization\n  how_to_obtain: Create API Key via the API Keys page in the console; the full key is shown once upon creation.\ndocs: https://docs.fit2cloud.com/ai-gateway/end%E2%80%91user-manual/api-keys/\n"
source_yaml_url: https://artifacts.apis.io/fit2cloud/authentication/fit2cloud-authentication.yml
summary_line: 1 scheme
tags:
- Cloud
- Open Source
- Infrastructure
- Artificial Intelligence
- Enterprise
---
