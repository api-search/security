---
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "sectigo.com"
  - 0 issuewild "amazon.com"
  - 0 issuewild "sectigo.com"
  - 0 issue "amazon.com"
  - 0 issue "pki.goog"
  dmarc: false
  dns_aid:
    checked: '2026-12-20'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: qsimulate.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - google
hosts:
- cert_expires: May  6 23:59:59 2027 GMT
  host: qsimulate.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: QSimulate Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for QSimulate, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: QSimulate
provider_slug: qsimulate
slug: qsimulate-domain-security
source_filename: qsimulate-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-20'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: qsimulate.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May  6 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: qsimulate.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"sectigo.com\"\n  - 0 issuewild \"amazon.com\"\n  - 0 issuewild \"sectigo.com\"\n  - 0 issue \"amazon.com\"\n  - 0 issue \"pki.goog\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-20'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/qsimulate/security/qsimulate-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Company
- Quantum Computing
- Pharmaceutical Research
- Simulation
- Life Sciences
---
