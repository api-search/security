---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-10'
    published: false
  dnssec: false
  domain: msc.com
  spf: true
hosts:
- cert_expires: Feb 10 23:59:59 2027 GMT
  host: www.msc.com
  hsts: null
  https: true
  tls_version: TLSv1.3
- cert_expires: Feb 26 09:10:02 2027 GMT
  host: developerportal.msc.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: MSC Mediterranean Shipping Company Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for MSC Mediterranean Shipping Company, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: MSC Mediterranean Shipping Company
provider_slug: msc-cargo
slug: msc-cargo-domain-security
source_filename: msc-cargo-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-10'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.msc.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 10 23:59:59 2027 GMT\n  hsts: null\n- host: developerportal.msc.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 26 09:10:02 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: msc.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-10'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/msc-cargo/security/msc-cargo-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Shipping
- Container Shipping
- Ocean Freight
- Logistics
- Supply Chain
- Maritime
- Cargo
- Bill of Lading
- Track and Trace
- Booking
- Instant Quote
- EDI
- EDIFACT
- IFTMIN
- DCSA
- Direct Integrations
- myMSC
- EDocs
- Geneva
---
