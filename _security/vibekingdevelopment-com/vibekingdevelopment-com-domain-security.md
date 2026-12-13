---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    agents: []
    checked: '2026-11-28'
    index:
    - alpn:
      - h2
      target: vibekingdevelopment.com
    published: true
  dnssec: true
  domain: vibekingdevelopment.com
  spf: true
hosts:
- cert_expires: Feb 18 20:04:56 2027 GMT
  host: vibekingdevelopment.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Vibeking Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Vibeking, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: Vibeking
provider_slug: vibekingdevelopment-com
slug: vibekingdevelopment-com-domain-security
source_filename: vibekingdevelopment-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-28'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: vibekingdevelopment.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 18 20:04:56 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: vibekingdevelopment.com\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-28'\n    published: true\n    index:\n    - target: vibekingdevelopment.com\n      alpn:\n      - h2\n    agents: []\n"
source_yaml_url: https://artifacts.apis.io/vibekingdevelopment-com/security/vibekingdevelopment-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- SEO
- Monitoring
- Artificial Intelligence
- Analytics
- Netherlands
---
