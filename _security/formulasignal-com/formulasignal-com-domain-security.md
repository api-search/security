---
api_specs:
- filename: formulasignal-com-category-api-openapi.yml
  format: yaml
  label: FormulaSignal Category API
  slug: formulasignal-com-category-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/formulasignal-com/openapi/formulasignal-com-category-api-openapi.yml
- filename: formulasignal-com-context-api-openapi.yml
  format: yaml
  label: FormulaSignal Context API
  slug: formulasignal-com-context-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/formulasignal-com/openapi/formulasignal-com-context-api-openapi.yml
- filename: formulasignal-com-ledger-api-openapi.yml
  format: yaml
  label: FormulaSignal Ledger API
  slug: formulasignal-com-ledger-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/formulasignal-com/openapi/formulasignal-com-ledger-api-openapi.yml
- filename: formulasignal-com-meta-api-openapi.yml
  format: yaml
  label: FormulaSignal Meta API
  slug: formulasignal-com-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/formulasignal-com/openapi/formulasignal-com-meta-api-openapi.yml
- filename: formulasignal-com-products-api-openapi.yml
  format: yaml
  label: FormulaSignal Products API
  slug: formulasignal-com-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/formulasignal-com/openapi/formulasignal-com-products-api-openapi.yml
- filename: formulasignal-com-record-api-openapi.yml
  format: yaml
  label: FormulaSignal Record API
  slug: formulasignal-com-record-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/formulasignal-com/openapi/formulasignal-com-record-api-openapi.yml
- filename: formulasignal-com-signals-api-openapi.yml
  format: yaml
  label: FormulaSignal Signals API
  slug: formulasignal-com-signals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/formulasignal-com/openapi/formulasignal-com-signals-api-openapi.yml
- filename: formulasignal-com-watch-api-openapi.yml
  format: yaml
  label: FormulaSignal Watch API
  slug: formulasignal-com-watch-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/formulasignal-com/openapi/formulasignal-com-watch-api-openapi.yml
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
  domain: formulasignal.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 20 02:29:58 2027 GMT
  host: formulasignal.com
  hsts: null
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
name: FormulaSignal Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for FormulaSignal, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: FormulaSignal
provider_slug: formulasignal-com
slug: formulasignal-com-domain-security
source_filename: formulasignal-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: formulasignal.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 20 02:29:58 2027 GMT\n  hsts: null\ndomains:\n- domain: formulasignal.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/formulasignal-com/security/formulasignal-com-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Health
- Supplements
- Monitoring
- Consumer App
- Nutrition
---
