---
api_specs:
- filename: screenshotink-com-openapi-generated.yml
  format: yaml
  label: screenshotink-com API
  slug: screenshotink-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/screenshotink-com/openapi/_ae-authored/screenshotink-com-openapi-generated.yml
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
  domain: screenshotink.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - ahrefs
  - google
hosts:
- cert_expires: Jan 24 08:56:22 2027 GMT
  host: screenshotink.com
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
name: screenshotink-com Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for screenshotink-com, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: screenshotink-com
provider_slug: screenshotink-com
slug: screenshotink-com-domain-security
source_filename: screenshotink-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: screenshotink.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 24 08:56:22 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: screenshotink.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - ahrefs\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/screenshotink-com/security/screenshotink-com-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Screenshots
- Automation
- Monitoring
- MCP
---
