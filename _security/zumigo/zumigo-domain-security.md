---
api_specs:
- filename: zumigo-openapi-generated.yml
  format: yaml
  label: Zumigo API
  slug: zumigo-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zumigo/openapi/_ae-authored/zumigo-openapi-generated.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-25'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: zumigo.com
  mta_sts: false
  mx: 7
  null_mx: false
  spf: true
  spf_all: none
  tls_rpt: false
  txt_verifications:
  - anthropic
  - google
hosts:
- cert_expires: Mar 14 16:50:46 2027 GMT
  host: zumigo.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Zumigo Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Zumigo, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Zumigo
provider_slug: zumigo
slug: zumigo-domain-security
source_filename: zumigo-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: zumigo.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 14 16:50:46 2027 GMT\n  hsts: false\ndomains:\n- domain: zumigo.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: none\n  txt_verifications:\n  - anthropic\n  - google\n  mx: 7\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-25'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/zumigo/security/zumigo-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Identity Verification
- Fraud Prevention
- KYC
---
