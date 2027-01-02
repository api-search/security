---
api_specs:
- filename: leakdata-io-alerts-api-openapi.yml
  format: yaml
  label: LeakData Alerts API
  slug: leakdata-io-alerts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/leakdata-io/openapi/leakdata-io-alerts-api-openapi.yml
- filename: leakdata-io-domains-api-openapi.yml
  format: yaml
  label: LeakData Domains API
  slug: leakdata-io-domains-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/leakdata-io/openapi/leakdata-io-domains-api-openapi.yml
- filename: leakdata-io-easm-api-openapi.yml
  format: yaml
  label: LeakData EASM API
  slug: leakdata-io-easm-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/leakdata-io/openapi/leakdata-io-easm-api-openapi.yml
- filename: leakdata-io-password-api-openapi.yml
  format: yaml
  label: LeakData Password API
  slug: leakdata-io-password-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/leakdata-io/openapi/leakdata-io-password-api-openapi.yml
- filename: leakdata-io-search-api-openapi.yml
  format: yaml
  label: LeakData Search API
  slug: leakdata-io-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/leakdata-io/openapi/leakdata-io-search-api-openapi.yml
- filename: leakdata-io-social-api-openapi.yml
  format: yaml
  label: LeakData Social API
  slug: leakdata-io-social-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/leakdata-io/openapi/leakdata-io-social-api-openapi.yml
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
      target: leakdata.io
    published: true
  dnssec: true
  dnssec_validated: false
  domain: leakdata.io
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - facebook
  - google
  - microsoft
hosts:
- cert_expires: Feb 19 00:51:40 2027 GMT
  host: leakdata.io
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
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: LeakData Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for LeakData, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: LeakData
provider_slug: leakdata-io
slug: leakdata-io-domain-security
source_filename: leakdata-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: leakdata.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 19 00:51:40 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: leakdata.io\n  dnssec: true\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - facebook\n  - google\n  - microsoft\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: true\n    index:\n    - target: leakdata.io\n      alpn:\n      - h2\n    agents: []\n"
source_yaml_url: https://artifacts.apis.io/leakdata-io/security/leakdata-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Data Breaches
- Digital Risk
- Cybersecurity
- Monitoring
- Intelligence
---
