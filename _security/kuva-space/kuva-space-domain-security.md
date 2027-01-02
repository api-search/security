---
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: kuvaspace.com
  mta_sts: true
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: true
  txt_verifications:
  - google
  - microsoft
hosts:
- cert_expires: Feb 27 02:41:48 2027 GMT
  host: kuvaspace.com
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
name: Kuva Space Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Kuva Space, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Kuva Space
provider_slug: kuva-space
slug: kuva-space-domain-security
source_filename: kuva-space-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: kuvaspace.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 27 02:41:48 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: kuvaspace.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/kuva-space/security/kuva-space-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Earth Observation
- Hyperspectral Imaging
- Satellite Imagery
- Remote Sensing
- Microsatellites
- Cube Sat
- Space
- Geospatial
- Planetary Intelligence
- Agriculture
- Aquaculture
- Environment
- Carbon Monitoring
- Deforestation
- Maritime Domain Awareness
- Safety And Security
- Crisis Response
- Climate
- Artificial Intelligence
- Insights As A Service
- Finland
- Nordic Space
- ESA InCubed
- Hyperfield
- Kuva Sense
---
