---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Hyphen Authentication
name_suffix: Authentication
oauth_flows: []
overview: Hyphen declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Hyphen
provider_slug: usehyphen
scheme_count: 1
schemes:
- algorithm: HMAC-SHA256, base64-encoded digest
  companion_headers:
  - X-Authorization-Timestamp
  confidence: medium
  credential: shared secret key
  evidence: https://github.com/usehyphen/hmac_client/blob/HEAD/app.js
  header: X-Authorization
  in: header
  name: hmac-signature
  signed_string: '`${route}-${JSON.stringify(body) or ""}-${timestampInSeconds}`'
  type: apiKey
slug: usehyphen-authentication
source_filename: usehyphen-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "name: Hyphen authentication\ngenerated: '2026-12-24'\nmethod: searched\nsource: https://github.com/usehyphen/hmac_client/blob/HEAD/app.js\ndocs: https://github.com/usehyphen/hmac_client\nnote: >-\n  Hyphen publishes no API reference; the password-protected help center (support.usehyphen.com, redirects to /access)\n  could not be read. The only public evidence of a request-signing scheme is the sample repo usehyphen/hmac_client in\n  Hyphen's verified GitHub org (blog: usehyphen.com), whose README says it \"Illustrates a simple hmac client implementation\".\n  It targets a local server (SERVER_URL 'http://localhost:8675', alternate 'http://192.168.1.99:8675') with routes\n  /health, /state, /entree/all, /entree/{entreeId} and /entree/submit -- consistent with an on-premises Makeline device\n  API, but the repo does not name the product. Recorded as observed sample code, not as documented contract.\nschemes:\n- name: hmac-signature\n  type: apiKey\n  in: header\n  header: X-Authorization\n\
  \  companion_headers:\n  - X-Authorization-Timestamp\n  algorithm: HMAC-SHA256, base64-encoded digest\n  signed_string: '`${route}-${JSON.stringify(body) or \"\"}-${timestampInSeconds}`'\n  credential: shared secret key\n  evidence: https://github.com/usehyphen/hmac_client/blob/HEAD/app.js\n  confidence: medium\n"
source_yaml_url: https://artifacts.apis.io/usehyphen/authentication/usehyphen-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Restaurant Technology
- Foodservice
- Food Robotics
- Kitchen Automation
- Hardware
---
