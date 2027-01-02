---
api_specs:
- filename: datasink-ing-documents-api-openapi.yml
  format: yaml
  label: DataSinking Documents API
  slug: datasink-ing-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/datasink-ing/openapi/datasink-ing-documents-api-openapi.yml
- filename: datasink-ing-exchanges-api-openapi.yml
  format: yaml
  label: DataSinking Exchanges API
  slug: datasink-ing-exchanges-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/datasink-ing/openapi/datasink-ing-exchanges-api-openapi.yml
- filename: datasink-ing-feedback-api-openapi.yml
  format: yaml
  label: DataSinking Feedback API
  slug: datasink-ing-feedback-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/datasink-ing/openapi/datasink-ing-feedback-api-openapi.yml
- filename: datasink-ing-free-key-api-openapi.yml
  format: yaml
  label: DataSinking Free Key API
  slug: datasink-ing-free-key-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/datasink-ing/openapi/datasink-ing-free-key-api-openapi.yml
- filename: datasink-ing-stocks-api-openapi.yml
  format: yaml
  label: DataSinking Stocks API
  slug: datasink-ing-stocks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/datasink-ing/openapi/datasink-ing-stocks-api-openapi.yml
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
  domain: datasink.ing
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 21 07:46:30 2027 GMT
  host: datasink.ing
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
- cert_expires: Jan 21 08:00:29 2027 GMT
  host: api.datasink.ing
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
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: DataSinking Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for DataSinking, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: DataSinking
provider_slug: datasink-ing
slug: datasink-ing-domain-security
source_filename: datasink-ing-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: datasink.ing\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 21 07:46:30 2027 GMT\n  hsts: false\n- host: api.datasink.ing\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 21 08:00:29 2027 GMT\n  hsts: null\ndomains:\n- domain: datasink.ing\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/datasink-ing/security/datasink-ing-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Finance
- Reports
- Markdown
- Data
---
