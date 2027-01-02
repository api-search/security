---
api_specs:
- filename: calculator-tools-openai-api-openapi.yml
  format: yaml
  label: Calculator Tools Openai API
  slug: calculator-tools-openai-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/calculator-tools/openapi/calculator-tools-openai-api-openapi.yml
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
  domain: calculator.tools
  mta_sts: false
  mx: 2
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - openai
hosts:
- cert_expires: Jun 22 12:48:47 2027 GMT
  host: calculator.tools
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jun 26 01:34:07 2027 GMT
  host: api.calculator.tools
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Calculator Tools Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Calculator Tools, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: Calculator Tools
provider_slug: calculator-tools
slug: calculator-tools-domain-security
source_filename: calculator-tools-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: calculator.tools\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 22 12:48:47 2027 GMT\n  hsts: false\n- host: api.calculator.tools\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 26 01:34:07 2027 GMT\n  hsts: false\ndomains:\n- domain: calculator.tools\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - openai\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/calculator-tools/security/calculator-tools-domain-security.yml
summary_line: TLSv1.3
tags:
- Artificial Intelligence
- No-Code
- Platform
- Calculator
- Tools
- Automation
---
