---
api_specs:
- filename: taxmeter-lt-agent-api-openapi.yml
  format: yaml
  label: Taxmeter Agent API
  slug: taxmeter-lt-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/taxmeter-lt/openapi/taxmeter-lt-agent-api-openapi.yml
- filename: taxmeter-lt-upload-api-openapi.yml
  format: yaml
  label: Taxmeter Upload API
  slug: taxmeter-lt-upload-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/taxmeter-lt/openapi/taxmeter-lt-upload-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: taxmeter.lt
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  5 14:21:44 2027 GMT
  host: taxmeter.lt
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
- host: app.taxmeter.lt
  https: false
  https_record:
    present: false
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Taxmeter Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Taxmeter, probed live across 2 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Taxmeter
provider_slug: taxmeter-lt
slug: taxmeter-lt-domain-security
source_filename: taxmeter-lt-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: taxmeter.lt\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  5 14:21:44 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: app.taxmeter.lt\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: taxmeter.lt\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/taxmeter-lt/security/taxmeter-lt-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Accounting
- Artificial Intelligence
- Bookkeeping
- VAT
- Lithuania
---
