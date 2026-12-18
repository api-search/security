---
api_specs:
- filename: getcomputable-com-index-api-openapi.yml
  format: yaml
  label: Computable Index API
  slug: getcomputable-com-index-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getcomputable-com/openapi/getcomputable-com-index-api-openapi.yml
- filename: getcomputable-com-methodology-api-openapi.yml
  format: yaml
  label: Computable Methodology API
  slug: getcomputable-com-methodology-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getcomputable-com/openapi/getcomputable-com-methodology-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-16'
    published: false
  dnssec: false
  domain: getcomputable.com
  spf: true
hosts:
- cert_expires: Feb  5 21:03:55 2027 GMT
  host: getcomputable.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Computable Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Computable, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Computable
provider_slug: getcomputable-com
slug: getcomputable-com-domain-security
source_filename: getcomputable-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-16'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: getcomputable.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  5 21:03:55 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: getcomputable.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-16'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/getcomputable-com/security/getcomputable-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- GPU Compute
- Price Index
- Marketplace
- AI Agents
- MCP
- Market Data
- Infrastructure
---
