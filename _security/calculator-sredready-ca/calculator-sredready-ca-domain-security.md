---
api_specs:
- filename: calculator-sredready-ca-estimate-api-openapi.yml
  format: yaml
  label: SredReady SR&ED Tax Credit API Estimate API
  slug: calculator-sredready-ca-estimate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/calculator-sredready-ca/openapi/calculator-sredready-ca-estimate-api-openapi.yml
- filename: calculator-sredready-ca-rules-api-openapi.yml
  format: yaml
  label: SredReady SR&ED Tax Credit API Rules API
  slug: calculator-sredready-ca-rules-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/calculator-sredready-ca/openapi/calculator-sredready-ca-rules-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: sredready.ca
  mta_sts: false
  mx: 1
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: May  3 03:16:56 2027 GMT
  host: calculator.sredready.ca
  hsts: false
  https: true
  https_record:
    alpn:
    - h2
    - h3
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: SredReady SR&ED Tax Credit API Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for SredReady SR&ED Tax Credit API, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF absent, DMARC absent.'
provider_name: SredReady SR&ED Tax Credit API
provider_slug: calculator-sredready-ca
slug: calculator-sredready-ca-domain-security
source_filename: calculator-sredready-ca-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: calculator.sredready.ca\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    - h3\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May  3 03:16:56 2027 GMT\n  hsts: false\ndomains:\n- domain: sredready.ca\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/calculator-sredready-ca/security/calculator-sredready-ca-domain-security.yml
summary_line: TLSv1.3 · DNSSEC
tags:
- Finance
- Tax
- Canada
- SR&ED
---
