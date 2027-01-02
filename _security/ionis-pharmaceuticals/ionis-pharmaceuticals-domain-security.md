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
  domain: ionispharma.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - miro
hosts:
- cert_expires: May 17 01:24:55 2027 GMT
  host: www.ionispharma.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- host: developer.ionispharma.com
  https: false
  https_record:
    present: false
- host: api.ionispharma.com
  https: false
  https_record:
    present: false
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Ionis Pharmaceuticals Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Ionis Pharmaceuticals, probed live across 3 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Ionis Pharmaceuticals
provider_slug: ionis-pharmaceuticals
slug: ionis-pharmaceuticals-domain-security
source_filename: ionis-pharmaceuticals-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.ionispharma.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 17 01:24:55 2027 GMT\n  hsts: null\n- host: developer.ionispharma.com\n  https_record:\n    present: false\n  https: false\n- host: api.ionispharma.com\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: ionispharma.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - miro\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/ionis-pharmaceuticals/security/ionis-pharmaceuticals-domain-security.yml
summary_line: TLSv1.3
tags:
- Pharmaceuticals
- Biotechnology
- RNA
---
