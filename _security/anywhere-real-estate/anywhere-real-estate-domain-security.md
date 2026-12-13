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
  domain: anywhere.re
  spf: true
hosts:
- cert_expires: Feb 24 23:59:59 2027 GMT
  host: anywhere.re
  hsts: false
  https: true
  tls_version: TLSv1.3
- cert_expires: Feb 11 20:41:12 2027 GMT
  host: developers.anywhere.re
  hsts: true
  hsts_max_age: 300
  https: true
  tls_version: TLSv1.3
- cert_expires: Feb 24 23:59:59 2027 GMT
  host: www.anywhere.re
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Anywhere Real Estate Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Anywhere Real Estate, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Anywhere Real Estate
provider_slug: anywhere-real-estate
slug: anywhere-real-estate-domain-security
source_filename: anywhere-real-estate-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-07'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: anywhere.re\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 24 23:59:59 2027 GMT\n  hsts: false\n- host: developers.anywhere.re\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 11 20:41:12 2027 GMT\n  hsts: true\n  hsts_max_age: 300\n- host: www.anywhere.re\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 24 23:59:59 2027 GMT\n  hsts: false\ndomains:\n- domain: anywhere.re\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-07'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/anywhere-real-estate/security/anywhere-real-estate-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Real Estate
- United States
- Property Listings
- MLS
- RESO
- Brokerage
- Franchising
- PropTech
- Title
- Escrow
- Relocation
- Leads
- Transaction
- Residential
---
