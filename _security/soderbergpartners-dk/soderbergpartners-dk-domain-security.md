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
  domain: soderbergpartners.dk
  spf: true
hosts:
- cert_expires: Feb 16 03:55:02 2027 GMT
  host: soderbergpartners.dk
  hsts: true
  hsts_max_age: 30758400
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Söderberg & Partners Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Söderberg & Partners, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Söderberg & Partners
provider_slug: soderbergpartners-dk
slug: soderbergpartners-dk-domain-security
source_filename: soderbergpartners-dk-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-14'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: soderbergpartners.dk\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 16 03:55:02 2027 GMT\n  hsts: true\n  hsts_max_age: 30758400\ndomains:\n- domain: soderbergpartners.dk\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-14'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/soderbergpartners-dk/security/soderbergpartners-dk-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Pensions
- Insurance
- Advisory
- Denmark
---
