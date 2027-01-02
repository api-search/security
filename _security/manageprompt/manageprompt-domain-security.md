---
api_specs:
- filename: manageprompt-actions-api-openapi.yml
  format: yaml
  label: ManagePrompt Actions API
  slug: manageprompt-actions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/manageprompt/openapi/manageprompt-actions-api-openapi.yml
- filename: manageprompt-sessions-api-openapi.yml
  format: yaml
  label: ManagePrompt Sessions API
  slug: manageprompt-sessions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/manageprompt/openapi/manageprompt-sessions-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "sectigo.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: manageprompt.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 11 01:12:53 2027 GMT
  host: manageprompt.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: ManagePrompt Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for ManagePrompt, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: ManagePrompt
provider_slug: manageprompt
slug: manageprompt-domain-security
source_filename: manageprompt-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: manageprompt.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 11 01:12:53 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: manageprompt.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"sectigo.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  spf: false\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/manageprompt/security/manageprompt-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Company
- LLM
- Debugging
- Open Source
- Developer Tools
---
