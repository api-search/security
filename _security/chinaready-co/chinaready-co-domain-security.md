---
api_specs:
- filename: chinaready-co-assistant-api-openapi.yml
  format: yaml
  label: Chinaready Assistant API
  slug: chinaready-co-assistant-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chinaready-co/openapi/chinaready-co-assistant-api-openapi.yml
- filename: chinaready-co-contact-api-openapi.yml
  format: yaml
  label: Chinaready Contact API
  slug: chinaready-co-contact-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chinaready-co/openapi/chinaready-co-contact-api-openapi.yml
- filename: chinaready-co-intake-api-openapi.yml
  format: yaml
  label: Chinaready Intake API
  slug: chinaready-co-intake-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chinaready-co/openapi/chinaready-co-intake-api-openapi.yml
- filename: chinaready-co-search-api-openapi.yml
  format: yaml
  label: Chinaready Search API
  slug: chinaready-co-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chinaready-co/openapi/chinaready-co-search-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  domain: chinaready.co
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 21 01:03:16 2027 GMT
  host: chinaready.co
  hsts: false
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb  8 11:28:22 2027 GMT
  host: mcp.chinaready.co
  hsts: null
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Chinaready Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Chinaready, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: Chinaready
provider_slug: chinaready-co
slug: chinaready-co-domain-security
source_filename: chinaready-co-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: chinaready.co\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 21 01:03:16 2027 GMT\n  hsts: false\n- host: mcp.chinaready.co\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  8 11:28:22 2027 GMT\n  hsts: null\ndomains:\n- domain: chinaready.co\n  dnssec: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/chinaready-co/security/chinaready-co-domain-security.yml
summary_line: TLSv1.3 · DNSSEC · DMARC
tags:
- Company
- China
- Market-Entry
- Content Delivery
- Hosting
- Compliance
- Mobile App Distribution
- Network Diagnostics
- MCP
---
