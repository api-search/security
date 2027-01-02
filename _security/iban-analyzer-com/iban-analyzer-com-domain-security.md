---
api_specs:
- filename: iban-analyzer-com-free-api-openapi.yml
  format: yaml
  label: IBAN Analyzer Free API
  slug: iban-analyzer-com-free-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/iban-analyzer-com/openapi/iban-analyzer-com-free-api-openapi.yml
- filename: iban-analyzer-com-lookup-api-openapi.yml
  format: yaml
  label: IBAN Analyzer Lookup API
  slug: iban-analyzer-com-lookup-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/iban-analyzer-com/openapi/iban-analyzer-com-lookup-api-openapi.yml
- filename: iban-analyzer-com-reference-api-openapi.yml
  format: yaml
  label: IBAN Analyzer Reference API
  slug: iban-analyzer-com-reference-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/iban-analyzer-com/openapi/iban-analyzer-com-reference-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-30'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: iban-analyzer.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 19 12:55:32 2027 GMT
  host: iban-analyzer.com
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
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: IBAN Analyzer Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for IBAN Analyzer, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: IBAN Analyzer
provider_slug: iban-analyzer-com
slug: iban-analyzer-com-domain-security
source_filename: iban-analyzer-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-30'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: iban-analyzer.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 19 12:55:32 2027 GMT\n  hsts: false\ndomains:\n- domain: iban-analyzer.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-30'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/iban-analyzer-com/security/iban-analyzer-com-domain-security.yml
summary_line: TLSv1.3 · DNSSEC · DMARC
tags:
- Finance
- Banking
- Validation
- API
- Open-Source
---
