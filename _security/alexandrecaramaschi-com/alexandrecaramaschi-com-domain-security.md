---
api_specs:
- filename: alexandrecaramaschi-com-mcp-api-openapi.yml
  format: yaml
  label: Brasil GEO MCP API
  slug: alexandrecaramaschi-com-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alexandrecaramaschi-com/openapi/alexandrecaramaschi-com-mcp-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    agents: []
    checked: '2026-12-17'
    index:
    - alpn:
      - mcp
      - h2
      - h3
      target: alexandrecaramaschi.com
    published: true
  dnssec: true
  dnssec_validated: true
  domain: alexandrecaramaschi.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 19 13:54:45 2027 GMT
  host: alexandrecaramaschi.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Brasil GEO Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Brasil GEO, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Brasil GEO
provider_slug: alexandrecaramaschi-com
slug: alexandrecaramaschi-com-domain-security
source_filename: alexandrecaramaschi-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: alexandrecaramaschi.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 19 13:54:45 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: alexandrecaramaschi.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: true\n    index:\n    - target: alexandrecaramaschi.com\n      alpn:\n      - mcp\n      - h2\n      - h3\n    agents: []\n"
source_yaml_url: https://artifacts.apis.io/alexandrecaramaschi-com/security/alexandrecaramaschi-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Consulting
- Generative Engine Optimization
- Artificial Intelligence
- SEO
- Brazil
---
