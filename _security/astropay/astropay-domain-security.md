---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-07'
    published: false
  dnssec: false
  domain: astropay.com
  spf: true
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-07'
    published: false
  dnssec: false
  domain: hibob.com
  spf: true
hosts:
- cert_expires: Jan 27 07:39:01 2027 GMT
  host: www.astropay.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
- cert_expires: May 29 23:59:59 2027 GMT
  host: developers.astropay.com
  hsts: false
  https: true
  tls_version: TLSv1.3
- cert_expires: Apr 10 11:14:01 2027 GMT
  host: api.hibob.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: AstroPay Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for AstroPay, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: AstroPay
provider_slug: astropay
slug: astropay-domain-security
source_filename: astropay-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-07'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.astropay.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 27 07:39:01 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: developers.astropay.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 29 23:59:59 2027 GMT\n  hsts: false\n- host: api.hibob.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 10 11:14:01 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: astropay.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-07'\n    published: false\n- domain: hibob.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-07'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/astropay/security/astropay-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Payments
- Payment Processing
- Payouts
- Wallets
- Digital Wallet
- Multi-Currency
- Cards
- Card Issuing
- Pix
- Latin America
- Brazil
- Argentina
- Mexico
- Chile
- Peru
- Colombia
- Uruguay
- Fintech
- Foreign Exchange
- Cross-Border Payments
- Checkout
- QR Payments
- Tokenization
- Embedded Finance
- Money Transfer
- Remittances
- Gaming Payments
- Marketplace Payments
- Payroll
---
