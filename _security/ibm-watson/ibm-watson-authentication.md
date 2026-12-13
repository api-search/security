---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: IBM Watson Authentication
name_suffix: Authentication
oauth_flows: []
overview: IBM Watson declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: IBM Watson
provider_slug: ibm-watson
scheme_count: 2
schemes:
- description: IAM tokens are temporary security credentials that are valid for up to 60 minutes; generated from an API key at the IBM Cloud IAM token service (grant_type urn:ibm:params:oauth:grant-type:apikey).
  name: IAM access token
  scheme: bearer
  token_url: https://iam.cloud.ibm.com/identity/token
  type: http
- description: Pass the API key with HTTP basic authentication, user name `apikey` and the key as the password.
  name: API key
  scheme: basic
  type: http
slug: ibm-watson-authentication
source_filename: ibm-watson-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "name: IBM Watson authentication\ngenerated: '2026-11-25'\nmethod: searched\nsource: https://cloud.ibm.com/docs/watson?topic=watson-iam\ndocs: https://cloud.ibm.com/docs/watson?topic=watson-iam\nsummary: IBM Watson services on IBM Cloud use IBM Cloud Identity and Access Management (IAM). You can pass either a bearer token in an authorization header or an API key.\nschemes:\n- type: http\n  scheme: bearer\n  name: IAM access token\n  description: IAM tokens are temporary security credentials that are valid for up to 60 minutes; generated from an API key at the IBM Cloud IAM token service (grant_type urn:ibm:params:oauth:grant-type:apikey).\n  token_url: https://iam.cloud.ibm.com/identity/token\n- type: http\n  scheme: basic\n  name: API key\n  description: Pass the API key with HTTP basic authentication, user name `apikey` and the key as the password.\n"
source_yaml_url: https://artifacts.apis.io/ibm-watson/authentication/ibm-watson-authentication.yml
summary_line: 2 schemes
tags:
- Artificial Intelligence
- IBM
- Machine Learning
- Natural Language Processing
- Speech Recognition
---
