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
  domain: smics.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - globalsign
  - microsoft
hosts:
- cert_expires: Jan 10 02:39:37 2027 GMT
  host: www.smics.com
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
name: Semiconductor Manufacturing International Corporation (SMIC) Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Semiconductor Manufacturing International Corporation (SMIC), probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Semiconductor Manufacturing International Corporation (SMIC)
provider_slug: semiconductor-manufacturing-international-corporation-smic
slug: semiconductor-manufacturing-international-corporation-smic-domain-security
source_filename: semiconductor-manufacturing-international-corporation-smic-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.smics.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 10 02:39:37 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: smics.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - globalsign\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/semiconductor-manufacturing-international-corporation-smic/security/semiconductor-manufacturing-international-corporation-smic-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Company
- Semiconductors
- Foundry
- China
- Manufacturing
- Technology
---
