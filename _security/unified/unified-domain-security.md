---
api_specs:
- filename: unified-health-api-openapi.yml
  format: yaml
  label: Unified Health API
  slug: unified-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unified/openapi/unified-health-api-openapi.yml
- filename: unified-unified-mcp-service-api-openapi.yml
  format: yaml
  label: Unified Unified Mcp Service API
  slug: unified-unified-mcp-service-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unified/openapi/unified-unified-mcp-service-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: unified.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - apple
  - microsoft
  - slack
hosts:
- cert_expires: Feb 12 05:23:48 2027 GMT
  host: www.unified.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jun 18 15:44:37 2027 GMT
  host: api.unified.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Unified Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Unified, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Unified
provider_slug: unified
slug: unified-domain-security
source_filename: unified-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.unified.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 12 05:23:48 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.unified.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 18 15:44:37 2027 GMT\n  hsts: null\ndomains:\n- domain: unified.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - apple\n  - microsoft\n  - slack\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/unified/security/unified-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Company
- Advertising
- Social Media
- Digital Advertising
- Marketing
- Analytics
- Media
- Agents
- MCP
---
