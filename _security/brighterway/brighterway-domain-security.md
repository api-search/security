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
  domain: brighterway.ai
  spf: true
hosts:
- cert_expires: Jun 26 02:13:36 2027 GMT
  host: www.brighterway.ai
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Brighterway Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Brighterway, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Brighterway
provider_slug: brighterway
slug: brighterway-domain-security
source_filename: brighterway-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-14'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.brighterway.ai\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 26 02:13:36 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: brighterway.ai\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-14'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/brighterway/security/brighterway-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Workers Compensation
- Insurance
- Claims Management
- Artificial Intelligence
- Insurtech
- Healthcare
---
