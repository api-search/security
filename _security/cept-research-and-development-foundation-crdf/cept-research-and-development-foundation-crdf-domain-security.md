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
  domain: crdf.org.in
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: none
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Jan 21 03:49:56 2027 GMT
  host: crdf.org.in
  hsts: false
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: CEPT Research and Development Foundation (CRDF) Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for CEPT Research and Development Foundation (CRDF), probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: CEPT Research and Development Foundation (CRDF)
provider_slug: cept-research-and-development-foundation-crdf
slug: cept-research-and-development-foundation-crdf-domain-security
source_filename: cept-research-and-development-foundation-crdf-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: crdf.org.in\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 21 03:49:56 2027 GMT\n  hsts: false\ndomains:\n- domain: crdf.org.in\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: none\n  txt_verifications: []\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/cept-research-and-development-foundation-crdf/security/cept-research-and-development-foundation-crdf-domain-security.yml
summary_line: TLSv1.3
tags:
- Company
- Research
- Urban Planning
- Water Management
- Heritage Conservation
---
