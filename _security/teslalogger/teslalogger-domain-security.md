---
api_specs:
- filename: teslalogger-openapi-generated.yml
  format: yaml
  label: TeslaLogger (self-hosted) API
  slug: teslalogger-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/teslalogger/openapi/_ae-authored/teslalogger-openapi-generated.yml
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
  domain: teslalogger.de
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Jan 26 21:15:47 2027 GMT
  host: teslalogger.de
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: TeslaLogger (self-hosted) Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for TeslaLogger (self-hosted), probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: TeslaLogger (self-hosted)
provider_slug: teslalogger
slug: teslalogger-domain-security
source_filename: teslalogger-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: teslalogger.de\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 26 21:15:47 2027 GMT\n  hsts: false\ndomains:\n- domain: teslalogger.de\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/teslalogger/security/teslalogger-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Automotive
- Data Logging
- Open Source
- Tesla
---
