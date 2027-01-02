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
  domain: gyenno.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - apple
  - globalsign
  - google
  - microsoft
hosts:
- cert_expires: Jun  5 08:26:04 2027 GMT
  host: gyenno.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: GYENNO Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for GYENNO, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.2); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: GYENNO
provider_slug: gyenno
slug: gyenno-domain-security
source_filename: gyenno-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: gyenno.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Jun  5 08:26:04 2027 GMT\n  hsts: false\ndomains:\n- domain: gyenno.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - apple\n  - globalsign\n  - google\n  - microsoft\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/gyenno/security/gyenno-domain-security.yml
summary_line: TLSv1.2
tags:
- Company
- Medical Devices
- Parkinson's Disease
- Assistive Technology
- Digital Health
- Wearables
- Neurology
- Consumer Health
---
