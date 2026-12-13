---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-07'
    published: false
  dnssec: false
  domain: americanexpress.com
  spf: true
hosts:
- cert_expires: Mar 24 23:59:59 2027 GMT
  host: www.americanexpress.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
- cert_expires: Mar 18 23:59:59 2027 GMT
  host: developer.americanexpress.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: American Express Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for American Express, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: American Express
provider_slug: american-express
slug: american-express-domain-security
source_filename: american-express-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-07'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.americanexpress.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 24 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: developer.americanexpress.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 18 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: americanexpress.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-07'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/american-express/security/american-express-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Credit Cards
- Financial Services
- Payments
- Card Network
- Tokenization
- Fraud Prevention
- Open Banking
- Rewards
- United States
- Fortune 100
- Banking
- Canada
- Schedule II Bank
- Foreign Bank Subsidiary
- Consumer-Driven Banking
---
