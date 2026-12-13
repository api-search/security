---
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    agents: []
    checked: '2026-11-27'
    index:
    - alpn:
      - mcp
      - h2
      target: value.us
    published: true
  dnssec: true
  domain: value.us
  spf: true
hosts:
- cert_expires: Dec 31 21:53:24 2026 GMT
  host: value.us
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: value-us Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for value-us, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC absent.'
provider_name: value-us
provider_slug: value-us
slug: value-us-domain-security
source_filename: value-us-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-27'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: value.us\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Dec 31 21:53:24 2026 GMT\n  hsts: false\ndomains:\n- domain: value.us\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: false\n  dns_aid:\n    checked: '2026-11-27'\n    published: true\n    index:\n    - target: value.us\n      alpn:\n      - mcp\n      - h2\n    agents: []\n"
source_yaml_url: https://artifacts.apis.io/value-us/security/value-us-domain-security.yml
summary_line: TLSv1.3 · DNSSEC
tags:
- Deals
- Retail Verification
- Discounts
---
