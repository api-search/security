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
  domain: westerncontainersales.com
  spf: true
hosts:
- cert_expires: Mar 13 23:59:59 2027 GMT
  host: westerncontainersales.com
  hsts: false
  https: true
  tls_version: TLSv1.3
- cert_expires: Feb 24 08:45:09 2027 GMT
  host: buy.westerncontainersales.com
  hsts: true
  hsts_max_age: 7889238
  https: true
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Western Container Sales Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Western Container Sales, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Western Container Sales
provider_slug: westerncontainersales-com
slug: westerncontainersales-com-domain-security
source_filename: westerncontainersales-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-07'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: westerncontainersales.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 13 23:59:59 2027 GMT\n  hsts: false\n- host: buy.westerncontainersales.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 24 08:45:09 2027 GMT\n  hsts: true\n  hsts_max_age: 7889238\ndomains:\n- domain: westerncontainersales.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-07'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/westerncontainersales-com/security/westerncontainersales-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Shipping
- Containers
- Logistics
- Sales
- Rentals
---
