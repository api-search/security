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
  domain: invisibleuniverse.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb  1 21:48:07 2027 GMT
  host: www.invisibleuniverse.com
  hsts: true
  hsts_max_age: 31556952
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Invisible Universe Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Invisible Universe, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: Invisible Universe
provider_slug: invisible-universe
slug: invisible-universe-domain-security
source_filename: invisible-universe-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.invisibleuniverse.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  1 21:48:07 2027 GMT\n  hsts: true\n  hsts_max_age: 31556952\ndomains:\n- domain: invisibleuniverse.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/invisible-universe/security/invisible-universe-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Company
- Consumer
- Entertainment
- Media
- Animation
- Artificial Intelligence
- Content Creation
- Intellectual Property
---
