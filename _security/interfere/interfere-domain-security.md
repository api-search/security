---
api_specs:
- filename: interfere-api-openapi.json
  format: json
  label: Interfere API API
  slug: interfere-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/interfere/openapi/_original/interfere-api-openapi.json
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    agents: []
    checked: '2026-12-17'
    index:
    - alpn:
      - h2
      - h3
      target: interfere.com
    published: true
  dnssec: true
  domain: interfere.com
  spf: true
hosts:
- cert_expires: Feb 14 18:31:14 2027 GMT
  host: interfere.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Interfere Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Interfere, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Interfere
provider_slug: interfere
slug: interfere-domain-security
source_filename: interfere-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: interfere.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 14 18:31:14 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: interfere.com\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: true\n    index:\n    - target: interfere.com\n      alpn:\n      - h2\n      - h3\n    agents: []\n"
source_yaml_url: https://artifacts.apis.io/interfere/security/interfere-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Observability
- DevOps
- Monitoring
- Incident Response
---
