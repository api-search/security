---
api_specs:
- filename: qomvia-com-badge-api-openapi.yml
  format: yaml
  label: Qomvia Badge API
  slug: qomvia-com-badge-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qomvia-com/openapi/qomvia-com-badge-api-openapi.yml
- filename: qomvia-com-feed-xml-api-openapi.yml
  format: yaml
  label: Qomvia Feed.xml API
  slug: qomvia-com-feed-xml-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qomvia-com/openapi/qomvia-com-feed-xml-api-openapi.yml
- filename: qomvia-com-llms-txt-api-openapi.yml
  format: yaml
  label: Qomvia Llms.txt API
  slug: qomvia-com-llms-txt-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qomvia-com/openapi/qomvia-com-llms-txt-api-openapi.yml
- filename: qomvia-com-market-api-openapi.yml
  format: yaml
  label: Qomvia Market API
  slug: qomvia-com-market-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qomvia-com/openapi/qomvia-com-market-api-openapi.yml
- filename: qomvia-com-oembed-api-openapi.yml
  format: yaml
  label: Qomvia Oembed API
  slug: qomvia-com-oembed-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qomvia-com/openapi/qomvia-com-oembed-api-openapi.yml
- filename: qomvia-com-scan-api-openapi.yml
  format: yaml
  label: Qomvia Scan API
  slug: qomvia-com-scan-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qomvia-com/openapi/qomvia-com-scan-api-openapi.yml
- filename: qomvia-com-score-api-openapi.yml
  format: yaml
  label: Qomvia Score API
  slug: qomvia-com-score-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qomvia-com/openapi/qomvia-com-score-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    agents: []
    checked: '2026-12-17'
    index:
    - alpn:
      - h2
      target: qomvia.com
    published: true
  dnssec: false
  dnssec_validated: false
  domain: qomvia.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 25 10:31:58 2027 GMT
  host: qomvia.com
  hsts: true
  hsts_max_age: 63072000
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
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Qomvia Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Qomvia, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=quarantine).'
provider_name: Qomvia
provider_slug: qomvia-com
slug: qomvia-com-domain-security
source_filename: qomvia-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: qomvia.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 25 10:31:58 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: qomvia.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: true\n    index:\n    - target: qomvia.com\n      alpn:\n      - h2\n    agents: []\n"
source_yaml_url: https://artifacts.apis.io/qomvia-com/security/qomvia-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Artificial Intelligence
- Commerce
- Agent Platform
- Monitoring
- Marketplace
---
