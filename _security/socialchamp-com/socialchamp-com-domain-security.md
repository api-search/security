---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    agents: []
    checked: '2026-11-24'
    index:
    - alpn:
      - h2
      target: mcp.socialchamp.com
    published: true
  dnssec: false
  domain: socialchamp.com
  spf: true
hosts:
- cert_expires: Jan 27 07:25:43 2027 GMT
  host: socialchamp.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Social Champ Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Social Champ, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Social Champ
provider_slug: socialchamp-com
slug: socialchamp-com-domain-security
source_filename: socialchamp-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: socialchamp.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 27 07:25:43 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: socialchamp.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-11-24'\n    published: true\n    index:\n    - target: mcp.socialchamp.com\n      alpn:\n      - h2\n    agents: []\n"
source_yaml_url: https://artifacts.apis.io/socialchamp-com/security/socialchamp-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Social Media
- Software-as-a-Service
- Artificial Intelligence
- Marketing
- Agency Tools
---
