---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-14'
    published: false
  dnssec: false
  domain: spiro.com
  spf: true
hosts:
- cert_expires: Feb  6 11:30:33 2027 GMT
  host: spiro.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Spiro Bike Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Spiro Bike, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Spiro Bike
provider_slug: spiro-bike
slug: spiro-bike-domain-security
source_filename: spiro-bike-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-14'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: spiro.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  6 11:30:33 2027 GMT\n  hsts: false\ndomains:\n- domain: spiro.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-14'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/spiro-bike/security/spiro-bike-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Experiential Marketing
- Brand Activations
- Event
- Digital Media
- Custom Exhibits
- Marketing Agency
---
