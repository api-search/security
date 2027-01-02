---
api_specs:
- filename: bizverify-account-api-openapi.yml
  format: yaml
  label: BizVerify Account API
  slug: bizverify-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bizverify/openapi/bizverify-account-api-openapi.yml
- filename: bizverify-auth-api-openapi.yml
  format: yaml
  label: BizVerify Auth API
  slug: bizverify-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bizverify/openapi/bizverify-auth-api-openapi.yml
- filename: bizverify-billing-api-openapi.yml
  format: yaml
  label: BizVerify Billing API
  slug: bizverify-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bizverify/openapi/bizverify-billing-api-openapi.yml
- filename: bizverify-entities-api-openapi.yml
  format: yaml
  label: BizVerify Entities API
  slug: bizverify-entities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bizverify/openapi/bizverify-entities-api-openapi.yml
- filename: bizverify-meta-api-openapi.yml
  format: yaml
  label: BizVerify Meta API
  slug: bizverify-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bizverify/openapi/bizverify-meta-api-openapi.yml
- filename: bizverify-public-api-openapi.yml
  format: yaml
  label: BizVerify Public API
  slug: bizverify-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bizverify/openapi/bizverify-public-api-openapi.yml
- filename: bizverify-search-api-openapi.yml
  format: yaml
  label: BizVerify Search API
  slug: bizverify-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bizverify/openapi/bizverify-search-api-openapi.yml
- filename: bizverify-tools-api-openapi.yml
  format: yaml
  label: BizVerify Tools API
  slug: bizverify-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bizverify/openapi/bizverify-tools-api-openapi.yml
- filename: bizverify-verification-api-openapi.yml
  format: yaml
  label: BizVerify Verification API
  slug: bizverify-verification-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bizverify/openapi/bizverify-verification-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    agents: []
    checked: '2026-12-20'
    index:
    - alpn:
      - h2
      target: api.bizverify.co
    published: true
  dnssec: true
  dnssec_validated: true
  domain: bizverify.co
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 24 08:16:38 2027 GMT
  host: bizverify.co
  hsts: false
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb 24 08:14:08 2027 GMT
  host: api.bizverify.co
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb 24 08:16:38 2027 GMT
  host: docs.bizverify.co
  hsts: false
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: BizVerify Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for BizVerify, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF absent, DMARC absent.'
provider_name: BizVerify
provider_slug: bizverify
slug: bizverify-domain-security
source_filename: bizverify-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-20'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: bizverify.co\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 24 08:16:38 2027 GMT\n  hsts: false\n- host: api.bizverify.co\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 24 08:14:08 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.bizverify.co\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 24 08:16:38 2027 GMT\n  hsts: false\ndomains:\n- domain: bizverify.co\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 0\n  null_mx:\
  \ false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-20'\n    published: true\n    index:\n    - target: api.bizverify.co\n      alpn:\n      - h2\n    agents: []\n"
source_yaml_url: https://artifacts.apis.io/bizverify/security/bizverify-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC
tags:
- Business Verification
- KYB
- Entity Verification
- Compliance
- MCP
- Agent-Native
- Developer Tools
---
