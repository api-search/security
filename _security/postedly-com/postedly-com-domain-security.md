---
api_specs:
- filename: postedly-com-api-openapi.json
  format: json
  label: Postedly Send API API
  slug: postedly-send-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/postedly-com/openapi/_original/postedly-com-api-openapi.json
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    agents: []
    checked: '2026-11-21'
    index:
    - alpn:
      - h2
      target: postedly.com
    published: true
  dnssec: true
  domain: postedly.com
  spf: true
hosts:
- cert_expires: Jan 26 23:25:28 2027 GMT
  host: postedly.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Postedly Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Postedly, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Postedly
provider_slug: postedly-com
slug: postedly-com-domain-security
source_filename: postedly-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-21'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: postedly.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 26 23:25:28 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: postedly.com\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-11-21'\n    published: true\n    index:\n    - target: postedly.com\n      alpn:\n      - h2\n    agents: []\n"
source_yaml_url: https://artifacts.apis.io/postedly-com/security/postedly-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Mail
- Fax
- Artificial Intelligence
- Automation
---
