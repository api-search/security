---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    agents: []
    checked: '2026-11-23'
    index:
    - alpn:
      - h2
      - h3
      target: ryanlindsey.me
    published: true
  dnssec: true
  domain: ryanlindsey.me
  spf: true
hosts:
- cert_expires: Jan 31 22:26:34 2027 GMT
  host: ryanlindsey.me
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Ryan Lindsey Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Ryan Lindsey, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Ryan Lindsey
provider_slug: ryanlindsey-me
slug: ryanlindsey-me-domain-security
source_filename: ryanlindsey-me-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-23'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: ryanlindsey.me\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 31 22:26:34 2027 GMT\n  hsts: false\ndomains:\n- domain: ryanlindsey.me\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-11-23'\n    published: true\n    index:\n    - target: ryanlindsey.me\n      alpn:\n      - h2\n      - h3\n    agents: []\n"
source_yaml_url: https://artifacts.apis.io/ryanlindsey-me/security/ryanlindsey-me-domain-security.yml
summary_line: TLSv1.3 · DNSSEC · DMARC
tags:
- Engineering
- AI Agents
- Resume
- Writing
- Artificial Intelligence
---
