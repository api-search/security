---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-11-26'
    published: false
  dnssec: false
  domain: tiniest.cloud
  spf: true
hosts:
- cert_expires: Jan  1 08:33:31 2027 GMT
  host: tiniest.cloud
  hsts: true
  hsts_max_age: 15552000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Tiniest Cloud Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Tiniest Cloud, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Tiniest Cloud
provider_slug: tiniest-cloud
slug: tiniest-cloud-domain-security
source_filename: tiniest-cloud-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-26'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: tiniest.cloud\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan  1 08:33:31 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\ndomains:\n- domain: tiniest.cloud\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-11-26'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/tiniest-cloud/security/tiniest-cloud-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Cloud
- Artificial Intelligence
- Hosting
- No-Code
- Free
---
