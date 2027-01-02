---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Sodyo Authentication
name_suffix: Authentication
oauth_flows: []
overview: Sodyo declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Sodyo
provider_slug: sodyo
scheme_count: 1
schemes:
- description: Project application key passed to SodyoSDK.init(your-app-key, ...) in the mobile SDKs. It is issued per project in the Qapture CMS Application Provider Module.
  evidence:
  - https://docs.qapture.co/cms-user-guide/application-provider-module
  - https://github.com/sodyo-ltd/react-native-sodyo-sdk
  in: sdk-init
  name: sodyo-app-key
  type: apiKey
slug: sodyo-authentication
source_filename: sodyo-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://docs.qapture.co/cms-user-guide/application-provider-module\ndocs: https://docs.qapture.co/cms-user-guide/application-provider-module\nnote: Sodyo publishes no web API and no securitySchemes. The only documented credential is the per-project application key the mobile SDKs take at init. It appears in the CMS Application Provider Module once support enables it (\"To enable, contact portalsupport@qapture.co\").\nschemes:\n- name: sodyo-app-key\n  type: apiKey\n  in: sdk-init\n  description: Project application key passed to SodyoSDK.init(your-app-key, ...) in the mobile SDKs. It is issued per project in the Qapture CMS Application Provider Module.\n  evidence:\n  - https://docs.qapture.co/cms-user-guide/application-provider-module\n  - https://github.com/sodyo-ltd/react-native-sodyo-sdk\n"
source_yaml_url: https://artifacts.apis.io/sodyo/authentication/sodyo-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Physical AI
- Computer Vision
- Visual Identification
- Scannable Codes
- Machine Readable Identity
- Interactive Engagement
---
