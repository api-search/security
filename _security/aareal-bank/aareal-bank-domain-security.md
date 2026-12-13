---
description: ''
domains:
- caa:
  - 0 issue "globalsign.com"
  - 0 issuewild "globalsign.com"
  - 0 issue "pki.goog"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-06'
    published: false
  dnssec: false
  domain: aareal-bank.com
  spf: true
hosts:
- cert_expires: Jan  7 14:51:25 2027 GMT
  host: aareal-bank.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Aareal Bank Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Aareal Bank, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Aareal Bank
provider_slug: aareal-bank
slug: aareal-bank-domain-security
source_filename: aareal-bank-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-06'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: aareal-bank.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan  7 14:51:25 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: aareal-bank.com\n  dnssec: false\n  caa:\n  - 0 issue \"globalsign.com\"\n  - 0 issuewild \"globalsign.com\"\n  - 0 issue \"pki.goog\"\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-06'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/aareal-bank/security/aareal-bank-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Banking
- Real Estate
- Finance
- Corporate Banking
- Germany
---
