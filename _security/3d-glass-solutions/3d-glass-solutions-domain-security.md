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
  domain: 3dgsinc.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - cisco
  - google
hosts:
- cert_expires: Mar 14 14:39:46 2027 GMT
  host: www.3dgsinc.com
  hsts: true
  hsts_max_age: 15552000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: 3D Glass Solutions Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for 3D Glass Solutions, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: 3D Glass Solutions
provider_slug: 3d-glass-solutions
slug: 3d-glass-solutions-domain-security
source_filename: 3d-glass-solutions-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.3dgsinc.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 14 14:39:46 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\ndomains:\n- domain: 3dgsinc.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - cisco\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/3d-glass-solutions/security/3d-glass-solutions-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Semiconductors
- Advanced Packaging
- Glass Substrates
- RF Components
- Photonics
- Manufacturing
- Hardware
- Company
---
