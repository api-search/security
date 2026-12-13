---
description: ''
domains:
- caa:
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  - 0 issue "ssl.com"
  - 0 issuewild "comodoca.com"
  - 0 issuewild "digicert.com; cansignhttpexchanges=yes"
  - 0 issuewild "entrust.com"
  - 0 issuewild "godaddy.com"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-06'
    published: false
  dnssec: false
  domain: lubbocknational.com
  spf: true
hosts:
- cert_expires: Feb 14 02:10:13 2027 GMT
  host: www.lubbocknational.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Lubbock National Bank Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Lubbock National Bank, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Lubbock National Bank
provider_slug: lubbock-national-bank
slug: lubbock-national-bank-domain-security
source_filename: lubbock-national-bank-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-06'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.lubbocknational.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 14 02:10:13 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: lubbocknational.com\n  dnssec: false\n  caa:\n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issue \"ssl.com\"\n  - 0 issuewild \"comodoca.com\"\n  - 0 issuewild \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issuewild \"entrust.com\"\n  - 0 issuewild \"godaddy.com\"\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-06'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/lubbock-national-bank/security/lubbock-national-bank-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Consumer Banking
- Business Banking
- Loans
- Credit Cards
- Treasury Management
- Digital Banking
- Mortgage
- Wealth Management
---
