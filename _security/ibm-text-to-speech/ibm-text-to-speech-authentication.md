---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: IBM Text to Speech Authentication
name_suffix: Authentication
oauth_flows: []
overview: IBM Text to Speech declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: IBM Text to Speech
provider_slug: ibm-text-to-speech
scheme_count: 2
schemes:
- description: 'API key as basic auth with username "apikey" (curl -X POST -u "apikey:{apikey}"); docs: "This tutorial uses an API key to authenticate. In production, use an IAM token."'
  scheme: basic
  type: http
- description: IBM Cloud IAM Bearer token for the service instance.
  scheme: bearer
  type: http
slug: ibm-text-to-speech-authentication
source_filename: ibm-text-to-speech-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "name: IBM Text to Speech authentication\ngenerated: '2026-11-25'\nmethod: searched\nsource: https://github.com/ibm-cloud-docs/text-to-speech/blob/master/getting-started.md\ndocs: https://cloud.ibm.com/docs/watson?topic=watson-iam\nschemes:\n- type: http\n  scheme: basic\n  description: 'API key as basic auth with username \"apikey\" (curl -X POST -u \"apikey:{apikey}\"); docs: \"This tutorial uses an API key to authenticate. In production, use an IAM token.\"'\n- type: http\n  scheme: bearer\n  description: IBM Cloud IAM Bearer token for the service instance.\n"
source_yaml_url: https://artifacts.apis.io/ibm-text-to-speech/authentication/ibm-text-to-speech-authentication.yml
summary_line: 2 schemes
tags:
- Artificial Intelligence
- Development
- IBM Cloud
- Public APIs
- Speech Synthesis
- Text-to-Speech
- Voice
- Watson
---
