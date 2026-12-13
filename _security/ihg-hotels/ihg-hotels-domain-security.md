---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-09'
    published: false
  dnssec: false
  domain: ihg.com
  spf: true
hosts:
- cert_expires: Mar 31 23:59:59 2027 GMT
  host: www.ihg.com
  hsts: null
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: IHG Hotels & Resorts Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for IHG Hotels & Resorts, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: IHG Hotels & Resorts
provider_slug: ihg-hotels
slug: ihg-hotels-domain-security
source_filename: ihg-hotels-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-09'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.ihg.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 31 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: ihg.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-09'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/ihg-hotels/security/ihg-hotels-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Travel
- United Kingdom
- Hospitality
- Hotels
- Booking
- Distribution
- GDS
- Loyalty
- Affiliates
---
