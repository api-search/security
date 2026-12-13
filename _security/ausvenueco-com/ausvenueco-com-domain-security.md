---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-09'
    published: false
  dnssec: false
  domain: ausvenueco.com.au
  spf: true
hosts:
- cert_expires: Mar  2 12:37:18 2027 GMT
  host: ausvenueco.com.au
  hsts: true
  hsts_max_age: 2592000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Australian Venue Co. Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Australian Venue Co., probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Australian Venue Co.
provider_slug: ausvenueco-com
slug: ausvenueco-com-domain-security
source_filename: ausvenueco-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-09'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: ausvenueco.com.au\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  2 12:37:18 2027 GMT\n  hsts: true\n  hsts_max_age: 2592000\ndomains:\n- domain: ausvenueco.com.au\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-09'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/ausvenueco-com/security/ausvenueco-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Venues
- Pubs
- Bars
- Event Spaces
- Hospitality
- Functions
- Australia
---
