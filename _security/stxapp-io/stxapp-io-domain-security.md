---
api_specs:
- filename: stxapp-io-openapi-generated.yml
  format: yaml
  label: STX Prediction Platform API
  slug: stxapp-io-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stxapp-io/openapi/_ae-authored/stxapp-io-openapi-generated.yml
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-31'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: stxapp.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  5 23:59:59 2027 GMT
  host: stxapp.io
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: STX Prediction Platform Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for STX Prediction Platform, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: STX Prediction Platform
provider_slug: stxapp-io
slug: stxapp-io-domain-security
source_filename: stxapp-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-31'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: stxapp.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  5 23:59:59 2027 GMT\n  hsts: false\ndomains:\n- domain: stxapp.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-31'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/stxapp-io/security/stxapp-io-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Prediction-Market
- Finance
- CFTC-Regulated
- API
---
