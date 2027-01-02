---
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
  domain: kevin.eu
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- host: www.kevin.eu
  https: false
  https_record:
    present: false
- host: api-reference.kevin.eu
  https: false
  https_record:
    present: false
- host: api.kevin.eu
  https: false
  https_record:
    present: false
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Kevin. Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Kevin., probed live across 3 host(s) and 1 registrable domain(s). Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Kevin.
provider_slug: kevin
slug: kevin-domain-security
source_filename: kevin-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.kevin.eu\n  https_record:\n    present: false\n  https: false\n- host: api-reference.kevin.eu\n  https_record:\n    present: false\n  https: false\n- host: api.kevin.eu\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: kevin.eu\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/kevin/security/kevin-domain-security.yml
summary_line: no transport/DNS hardening detected
tags:
- Company
- Payments
- Open Banking
- Account-to-Account
- PSD2
- Fintech
- Bank Payments
- Payment Initiation
- Account Information
- Europe
---
