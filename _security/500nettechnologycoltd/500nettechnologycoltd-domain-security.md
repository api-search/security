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
  domain: 500net.com.tw
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ?all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 20 10:00:26 2027 GMT
  host: www.500net.com.tw
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: 500net Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for 500net, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: 500net
provider_slug: 500nettechnologycoltd
slug: 500nettechnologycoltd-domain-security
source_filename: 500nettechnologycoltd-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.500net.com.tw\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 20 10:00:26 2027 GMT\n  hsts: false\ndomains:\n- domain: 500net.com.tw\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ?all\n  txt_verifications: []\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/500nettechnologycoltd/security/500nettechnologycoltd-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Systems Integration
- Smart Buildings
- Smart Factory
- IoT
- Artificial Intelligence
- Energy Management
- Building Automation
- Smart Parking
- ESG
- Taiwan
---
