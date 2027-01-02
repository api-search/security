---
api_specs:
- filename: yotpo-authentication-api-openapi.yml
  format: yaml
  label: Yotpo Authentication API
  slug: yotpo-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/yotpo/openapi/yotpo-authentication-api-openapi.yml
- filename: yotpo-loyalty-api-openapi.yml
  format: yaml
  label: Yotpo Loyalty API
  slug: yotpo-loyalty-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/yotpo/openapi/yotpo-loyalty-api-openapi.yml
- filename: yotpo-reviews-api-openapi.yml
  format: yaml
  label: Yotpo Reviews API
  slug: yotpo-reviews-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/yotpo/openapi/yotpo-reviews-api-openapi.yml
- filename: yotpo-subscriptions-api-openapi.yml
  format: yaml
  label: Yotpo Subscriptions API
  slug: yotpo-subscriptions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/yotpo/openapi/yotpo-subscriptions-api-openapi.yml
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: yotpo.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - atlassian
  - google
  - hubspot
hosts:
- cert_expires: Jun 26 10:26:26 2027 GMT
  host: www.yotpo.com
  hsts: false
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Jun 26 10:26:26 2027 GMT
  host: apidocs.yotpo.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
- cert_expires: Feb 24 23:59:59 2027 GMT
  host: api.yotpo.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Yotpo Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Yotpo, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Yotpo
provider_slug: yotpo
slug: yotpo-domain-security
source_filename: yotpo-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.yotpo.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 26 10:26:26 2027 GMT\n  hsts: false\n- host: apidocs.yotpo.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Jun 26 10:26:26 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.yotpo.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 24 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: yotpo.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - google\n  - hubspot\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: quarantine\n\
  \  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/yotpo/security/yotpo-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- E-Commerce
- Reviews
- Loyalty
- Retention Marketing
- UGC
- Loyalty & Incentives
---
