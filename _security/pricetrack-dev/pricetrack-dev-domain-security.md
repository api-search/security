---
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-11-21'
    published: false
  dnssec: false
  domain: pricetrack.dev
  spf: true
hosts:
- cert_expires: Dec 28 15:06:07 2026 GMT
  host: pricetrack.dev
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: PriceTrack Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for PriceTrack, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: PriceTrack
provider_slug: pricetrack-dev
slug: pricetrack-dev-domain-security
source_filename: pricetrack-dev-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-21'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: pricetrack.dev\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Dec 28 15:06:07 2026 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: pricetrack.dev\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: false\n  dns_aid:\n    checked: '2026-11-21'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/pricetrack-dev/security/pricetrack-dev-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Software-as-a-Service
- Pricing
- Data
- Monitoring
---
