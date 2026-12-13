---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-10'
    published: false
  dnssec: false
  domain: reso.org
  spf: true
hosts:
- cert_expires: Feb 15 22:50:56 2027 GMT
  host: www.reso.org
  hsts: false
  https: true
  tls_version: TLSv1.3
- cert_expires: Jan 31 06:02:19 2027 GMT
  host: tools.reso.org
  hsts: false
  https: true
  tls_version: TLSv1.3
- cert_expires: Feb  2 23:59:59 2027 GMT
  host: services.reso.org
  hsts: null
  https: true
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: RESO (Real Estate Standards Organization) Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for RESO (Real Estate Standards Organization), probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: RESO (Real Estate Standards Organization)
provider_slug: reso
slug: reso-domain-security
source_filename: reso-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-10'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.reso.org\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 15 22:50:56 2027 GMT\n  hsts: false\n- host: tools.reso.org\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 31 06:02:19 2027 GMT\n  hsts: false\n- host: services.reso.org\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  2 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: reso.org\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-10'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/reso/security/reso-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Real Estate
- United States
- RESO
- MLS
- Property Listings
- Data Standards
- OData
- Industry Body
- IDX
- PropTech
---
