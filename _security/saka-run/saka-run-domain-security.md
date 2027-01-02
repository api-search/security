---
api_specs:
- filename: saka-run-account-api-openapi.yml
  format: yaml
  label: saka-run Account API
  slug: saka-run-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/saka-run/openapi/saka-run-account-api-openapi.yml
- filename: saka-run-data-api-openapi.yml
  format: yaml
  label: saka-run Data API
  slug: saka-run-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/saka-run/openapi/saka-run-data-api-openapi.yml
- filename: saka-run-sandbox-api-openapi.yml
  format: yaml
  label: saka-run Sandbox API
  slug: saka-run-sandbox-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/saka-run/openapi/saka-run-sandbox-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: saka.run
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  9 23:21:57 2027 GMT
  host: saka.run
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
name: saka-run Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for saka-run, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: saka-run
provider_slug: saka-run
slug: saka-run-domain-security
source_filename: saka-run-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: saka.run\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  9 23:21:57 2027 GMT\n  hsts: false\ndomains:\n- domain: saka.run\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/saka-run/security/saka-run-domain-security.yml
summary_line: TLSv1.3
tags:
- Company
- Data
- Prospecting
- Marketing
- Software-as-a-Service
---
