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
  domain: advancednanotherapies.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - microsoft
hosts:
- cert_expires: Feb 22 08:24:24 2027 GMT
  host: advancednanotherapies.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Advanced NanoTherapies Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Advanced NanoTherapies, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Advanced NanoTherapies
provider_slug: advanced-nanotherapies
slug: advanced-nanotherapies-domain-security
source_filename: advanced-nanotherapies-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: advancednanotherapies.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 22 08:24:24 2027 GMT\n  hsts: false\ndomains:\n- domain: advancednanotherapies.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/advanced-nanotherapies/security/advanced-nanotherapies-domain-security.yml
summary_line: TLSv1.3
tags:
- Company
- Medical Devices
- Medical Technology
- Healthcare
- Life Sciences
- Nanotechnology
- Cardiovascular
- Drug Delivery
---
