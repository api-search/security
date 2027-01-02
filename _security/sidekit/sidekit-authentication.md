---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: SideKit Authentication
name_suffix: Authentication
oauth_flows: []
overview: SideKit declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: SideKit
provider_slug: sidekit
scheme_count: 2
schemes:
- description: '"Your API key is a unique identifier used to authenticate your app''s requests to SideKit." Found in the dashboard app settings.'
  in: sdk-configuration
  name: apiKey
  rotation: '"If your API key is compromised, you can generate a new one by clicking the Rotate button." Rotation is irreversible: older app versions using the old key stop sending signals and version gates are no longer enforced on them.'
  type: apiKey
- description: Not documented in the SDK docs. api.appsidekit.com serves an RFC 9728 protected-resource document naming https://auth.appsidekit.com/ as its authorization server with header bearer tokens; auth.appsidekit.com serves OAuth/OIDC discovery (authorization, token, device-code endpoints; scopes openid, profile, offline_access, email). Recorded from the served well-known documents only.
  discovery:
  - https://api.appsidekit.com/.well-known/oauth-protected-resource
  - https://auth.appsidekit.com/.well-known/openid-configuration
  flows:
  - authorizationCode
  - deviceCode
  name: oauth2-bearer (observed)
  type: oauth2
slug: sidekit-authentication
source_filename: sidekit-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "name: SideKit authentication\ngenerated: '2026-12-23'\nmethod: searched\nsource:\n- https://docs.appsidekit.com/ios/helpers/find-api-key\n- https://docs.appsidekit.com/ios/getting-started/configure-sidekit\n- well-known/sidekit-api-oauth-protected-resource.json\ndocs: https://docs.appsidekit.com/ios/helpers/find-api-key\nsummary: The SDKs authenticate app requests with a per-app API key copied from the app's settings in the SideKit dashboard and passed to the SDK configure call. No public HTTP API reference is published; the key is used by the first-party iOS, React Native and Android SDKs.\nschemes:\n- name: apiKey\n  type: apiKey\n  in: sdk-configuration\n  description: '\"Your API key is a unique identifier used to authenticate your app''s requests to SideKit.\" Found in the dashboard app settings.'\n  rotation: '\"If your API key is compromised, you can generate a new one by clicking the Rotate button.\" Rotation is irreversible: older app versions using the old key stop\
  \ sending signals and version gates are no longer enforced on them.'\n- name: oauth2-bearer (observed)\n  type: oauth2\n  flows:\n  - authorizationCode\n  - deviceCode\n  description: Not documented in the SDK docs. api.appsidekit.com serves an RFC 9728 protected-resource document naming https://auth.appsidekit.com/ as its authorization server with header bearer tokens; auth.appsidekit.com serves OAuth/OIDC discovery (authorization, token, device-code endpoints; scopes openid, profile, offline_access, email). Recorded from the served well-known documents only.\n  discovery:\n  - https://api.appsidekit.com/.well-known/oauth-protected-resource\n  - https://auth.appsidekit.com/.well-known/openid-configuration\n"
source_yaml_url: https://artifacts.apis.io/sidekit/authentication/sidekit-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Mobile
- SDK
- Feature Flags
- Analytics
- Remote Config
- Version Management
- iOS
- React Native
- Android
---
