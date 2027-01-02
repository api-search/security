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
  domain: infinitedfiber.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
hosts:
- cert_expires: Jan 22 11:11:56 2027 GMT
  host: infinitedfiber.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Infinitedfibercompany Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Infinitedfibercompany, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Infinitedfibercompany
provider_slug: infinitedfibercompany
slug: infinitedfibercompany-domain-security
source_filename: infinitedfibercompany-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: infinitedfiber.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 22 11:11:56 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: infinitedfiber.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/infinitedfibercompany/security/infinitedfibercompany-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Circular Economy
- Textile
- Sustainability
- Finland
---
