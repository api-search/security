---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-14'
    published: false
  dnssec: false
  domain: akulaku.com
  spf: true
hosts:
- cert_expires: Mar 21 23:59:59 2027 GMT
  host: www.akulaku.com
  hsts: false
  https: true
  tls_version: TLSv1.2
- cert_expires: Mar 21 23:59:59 2027 GMT
  host: developer.akulaku.com
  hsts: false
  https: true
  tls_version: TLSv1.2
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Akulaku Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Akulaku, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.2); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Akulaku
provider_slug: akulaku
slug: akulaku-domain-security
source_filename: akulaku-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-14'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.akulaku.com\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Mar 21 23:59:59 2027 GMT\n  hsts: false\n- host: developer.akulaku.com\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Mar 21 23:59:59 2027 GMT\n  hsts: false\ndomains:\n- domain: akulaku.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-14'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/akulaku/security/akulaku-domain-security.yml
summary_line: TLSv1.2 · DMARC
tags:
- Company
- Fintech
- Buy Now Pay Later
- E-Commerce
- Payments
- Digital Banking
- Merchant Platform
- Southeast Asia
---
