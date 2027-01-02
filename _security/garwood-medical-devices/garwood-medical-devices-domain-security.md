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
  domain: garwoodmedicaldevices.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: May 12 19:21:57 2027 GMT
  host: garwoodmedicaldevices.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Garwood Medical Devices Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Garwood Medical Devices, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: Garwood Medical Devices
provider_slug: garwood-medical-devices
slug: garwood-medical-devices-domain-security
source_filename: garwood-medical-devices-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: garwoodmedicaldevices.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 12 19:21:57 2027 GMT\n  hsts: false\ndomains:\n- domain: garwoodmedicaldevices.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/garwood-medical-devices/security/garwood-medical-devices-domain-security.yml
summary_line: TLSv1.3
tags:
- Medical Devices
- Implant Infection Control
- FDA Investigation
---
