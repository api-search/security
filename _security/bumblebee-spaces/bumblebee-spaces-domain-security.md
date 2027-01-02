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
  domain: bumblebeespaces.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 17 06:19:51 2027 GMT
  host: www.bumblebeespaces.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Bumblebee Spaces Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Bumblebee Spaces, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Bumblebee Spaces
provider_slug: bumblebee-spaces
slug: bumblebee-spaces-domain-security
source_filename: bumblebee-spaces-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.bumblebeespaces.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 17 06:19:51 2027 GMT\n  hsts: false\ndomains:\n- domain: bumblebeespaces.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/bumblebee-spaces/security/bumblebee-spaces-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Smart Home
- Robotics
- Storage
- Home Automation
- Consumer Hardware
- IoT
- Mobile App
---
