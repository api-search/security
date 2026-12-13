---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-08'
    published: false
  dnssec: false
  domain: evri.com
  spf: true
hosts:
- cert_expires: Jun  4 06:42:10 2027 GMT
  host: www.evri.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Evri Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Evri, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Evri
provider_slug: evri
slug: evri-domain-security
source_filename: evri-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-08'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.evri.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun  4 06:42:10 2027 GMT\n  hsts: false\ndomains:\n- domain: evri.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-08'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/evri/security/evri-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Logistics
- Supply Chain
- United Kingdom
- Parcel
- Last Mile Delivery
- Couriers
- Track and Trace
- Returns
- E-Commerce
- Shipping
---
