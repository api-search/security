---
api_specs:
- filename: goodays-core-api-openapi.yml
  format: yaml
  label: Goodays Core API
  slug: goodays-core-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/goodays/openapi/goodays-core-api-openapi.yml
- filename: goodays-dashboard-api-openapi.yml
  format: yaml
  label: Goodays Dashboard API
  slug: goodays-dashboard-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/goodays/openapi/goodays-dashboard-api-openapi.yml
- filename: goodays-events-api-openapi.yml
  format: yaml
  label: Goodays Events API
  slug: goodays-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/goodays/openapi/goodays-events-api-openapi.yml
- filename: goodays-response-api-openapi.yml
  format: yaml
  label: Goodays Response API
  slug: goodays-response-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/goodays/openapi/goodays-response-api-openapi.yml
- filename: goodays-session-api-openapi.yml
  format: yaml
  label: Goodays Session API
  slug: goodays-session-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/goodays/openapi/goodays-session-api-openapi.yml
- filename: goodays-solicitation-api-openapi.yml
  format: yaml
  label: Goodays Solicitation API
  slug: goodays-solicitation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/goodays/openapi/goodays-solicitation-api-openapi.yml
- filename: goodays-stats-api-openapi.yml
  format: yaml
  label: Goodays Stats API
  slug: goodays-stats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/goodays/openapi/goodays-stats-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: goodays.co
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - google
  - microsoft
  - openai
hosts:
- cert_expires: May  2 23:59:59 2027 GMT
  host: goodays.co
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 28 23:14:36 2027 GMT
  host: apidocs.goodays.co
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Mar 21 23:59:59 2027 GMT
  host: api.goodays.co
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Goodays Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Goodays, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Goodays
provider_slug: goodays
slug: goodays-domain-security
source_filename: goodays-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: goodays.co\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May  2 23:59:59 2027 GMT\n  hsts: false\n- host: apidocs.goodays.co\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 28 23:14:36 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.goodays.co\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 21 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: goodays.co\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - google\n  - microsoft\n  - openai\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy:\
  \ none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/goodays/security/goodays-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Customer Experience
- Customer Feedback
- Voice of the Customer
- Surveys
- NPS
- Reviews
- Retail
- CRM
- Software-as-a-Service
---
