---
api_specs:
- filename: idarti-com-openapi.yml
  format: yaml
  label: ID ArtCraft Public API
  slug: idarti-com-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/idarti-com/openapi/idarti-com-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    agents: []
    checked: '2026-12-16'
    index:
    - alpn:
      - h2
      target: idarti.com
    published: true
  dnssec: true
  domain: idarti.com
  spf: true
hosts:
- cert_expires: Feb 10 22:47:58 2027 GMT
  host: idarti.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: ID ArtCraft Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for ID ArtCraft, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: ID ArtCraft
provider_slug: idarti-com
slug: idarti-com-domain-security
source_filename: idarti-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-16'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: idarti.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 10 22:47:58 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: idarti.com\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-16'\n    published: true\n    index:\n    - target: idarti.com\n      alpn:\n      - h2\n    agents: []\n"
source_yaml_url: https://artifacts.apis.io/idarti-com/security/idarti-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- MCP
- Cybersecurity
- Art
- Web3
- NIS2
- IoT Security
- Maritime
- x402
---
