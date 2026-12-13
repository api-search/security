---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-11-23'
    published: false
  dnssec: false
  domain: reqlio.eu
  spf: true
hosts:
- cert_expires: Jan 28 23:05:19 2027 GMT
  host: reqlio.eu
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Reqlio Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Reqlio, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Reqlio
provider_slug: reqlio-eu
slug: reqlio-eu-domain-security
source_filename: reqlio-eu-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-23'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: reqlio.eu\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 28 23:05:19 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: reqlio.eu\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-11-23'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/reqlio-eu/security/reqlio-eu-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Requirements Management
- Systems Engineering
- Artificial Intelligence
- EU-hosted
- Collaboration
---
