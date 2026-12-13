---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-06'
    published: false
  dnssec: false
  domain: looperinsights.com
  spf: true
hosts:
- cert_expires: Mar  4 22:30:53 2027 GMT
  host: looperinsights.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Looperinsights Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Looperinsights, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Looperinsights
provider_slug: looperinsights
slug: looperinsights-domain-security
source_filename: looperinsights-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-06'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: looperinsights.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  4 22:30:53 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: looperinsights.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-06'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/looperinsights/security/looperinsights-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Artificial Intelligence
- Analytics
- Media
- Streaming
- Insights
- Data
---
