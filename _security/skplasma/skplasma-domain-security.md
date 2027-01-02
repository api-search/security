---
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-21'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: skplasma.com
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb  9 04:21:27 2027 GMT
  host: www.skplasma.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: SK Plasma Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for SK Plasma, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: SK Plasma
provider_slug: skplasma
slug: skplasma-domain-security
source_filename: skplasma-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-21'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.skplasma.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  9 04:21:27 2027 GMT\n  hsts: null\ndomains:\n- domain: skplasma.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-21'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/skplasma/security/skplasma-domain-security.yml
summary_line: TLSv1.3
tags:
- Biotechnology
- Healthcare
- Blood Products
- South Korea
- SK Group
---
