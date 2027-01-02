---
api_specs:
- filename: bloom-credit-consumers-api-openapi.yml
  format: yaml
  label: Bloom Credit Consumers API
  slug: bloom-credit-consumers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bloom-credit/openapi/bloom-credit-consumers-api-openapi.yml
- filename: bloom-credit-credit-reports-api-openapi.yml
  format: yaml
  label: Bloom Credit Reports API
  slug: bloom-credit-credit-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bloom-credit/openapi/bloom-credit-credit-reports-api-openapi.yml
- filename: bloom-credit-credit-scores-api-openapi.yml
  format: yaml
  label: Bloom Credit Scores API
  slug: bloom-credit-credit-scores-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bloom-credit/openapi/bloom-credit-credit-scores-api-openapi.yml
- filename: bloom-credit-monitoring-api-openapi.yml
  format: yaml
  label: Bloom Credit Monitoring API
  slug: bloom-credit-monitoring-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bloom-credit/openapi/bloom-credit-monitoring-api-openapi.yml
- filename: bloom-credit-trade-lines-api-openapi.yml
  format: yaml
  label: Bloom Credit Trade Lines API
  slug: bloom-credit-trade-lines-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bloom-credit/openapi/bloom-credit-trade-lines-api-openapi.yml
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: bloomcredit.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - google
  - twilio
hosts:
- cert_expires: Jan 28 21:12:37 2027 GMT
  host: bloomcredit.io
  hsts: true
  hsts_max_age: 63072000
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
- cert_expires: Mar  5 04:23:50 2027 GMT
  host: api.bloomcredit.io
  hsts: null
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
- host: api.sandbox.bloomcredit.io
  https: false
  https_record:
    present: false
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Bloom Credit Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Bloom Credit, probed live across 3 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Bloom Credit
provider_slug: bloom-credit
slug: bloom-credit-domain-security
source_filename: bloom-credit-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: bloomcredit.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 28 21:12:37 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.bloomcredit.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  5 04:23:50 2027 GMT\n  hsts: null\n- host: api.sandbox.bloomcredit.io\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: bloomcredit.io\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - apple\n  - google\n  - twilio\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy:\
  \ quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/bloom-credit/security/bloom-credit-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Credit Bureau
- Credit Reports
- Credit Score
- Fintech
- Lending
- Personal Finance
---
