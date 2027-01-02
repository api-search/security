---
api_specs:
- filename: xdcai-tech-openapi-generated.yml
  format: yaml
  label: XDC AI API
  slug: xdcai-tech-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xdcai-tech/openapi/_ae-authored/xdcai-tech-openapi-generated.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "pki.goog"
  - 0 issue "sectigo.com"
  - 0 issue "letsencrypt.org"
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: xdcai.tech
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 30 04:17:08 2027 GMT
  host: xdcai.tech
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 30 04:17:08 2027 GMT
  host: docs.xdcai.tech
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 31 09:04:32 2027 GMT
  host: public-facilitator.xdcai.tech
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: XDC AI Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for XDC AI, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: XDC AI
provider_slug: xdcai-tech
slug: xdcai-tech-domain-security
source_filename: xdcai-tech-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: xdcai.tech\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 30 04:17:08 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.xdcai.tech\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 30 04:17:08 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: public-facilitator.xdcai.tech\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 31 09:04:32 2027 GMT\n  hsts: null\ndomains:\n- domain: xdcai.tech\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"pki.goog\"\n  - 0 issue \"sectigo.com\"\n  - 0 issue \"letsencrypt.org\"\n  spf: false\n  txt_verifications:\n  - google\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n\
  \    published: false\n"
source_yaml_url: https://artifacts.apis.io/xdcai-tech/security/xdcai-tech-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Artificial Intelligence
- Payments
- Blockchain
- Autonomous Agents
- XDCNetwork
---
