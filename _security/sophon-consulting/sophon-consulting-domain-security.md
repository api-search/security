---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    agents: []
    checked: '2026-11-25'
    index:
    - alpn:
      - h2
      target: www.sophon.consulting
    published: true
  dnssec: true
  domain: sophon.consulting
  spf: true
hosts:
- cert_expires: Dec 25 21:53:07 2026 GMT
  host: sophon.consulting
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Sophon Consulting Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Sophon Consulting, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: Sophon Consulting
provider_slug: sophon-consulting
slug: sophon-consulting-domain-security
source_filename: sophon-consulting-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-25'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: sophon.consulting\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Dec 25 21:53:07 2026 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: sophon.consulting\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-25'\n    published: true\n    index:\n    - target: www.sophon.consulting\n      alpn:\n      - h2\n    agents: []\n"
source_yaml_url: https://artifacts.apis.io/sophon-consulting/security/sophon-consulting-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Artificial Intelligence
- Consulting
- Applied-Intelligence
- Automation
- Engineering
---
