---
api_specs:
- filename: toolsmonk-com-catalog-api-openapi.yml
  format: yaml
  label: ToolsMonk Catalog API
  slug: toolsmonk-com-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/toolsmonk-com/openapi/toolsmonk-com-catalog-api-openapi.yml
- filename: toolsmonk-com-mcp-api-openapi.yml
  format: yaml
  label: ToolsMonk MCP API
  slug: toolsmonk-com-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/toolsmonk-com/openapi/toolsmonk-com-mcp-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 iodef "mailto:support@toolsmonk.com"
  - 0 issue "comodoca.com"
  - 0 issue "digicert.com; cansignhttpexchanges=yes"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  - 0 issue "sectigo.com"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: toolsmonk.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - openai
hosts:
- cert_expires: Feb 17 11:17:24 2027 GMT
  host: toolsmonk.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: ToolsMonk Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for ToolsMonk, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: ToolsMonk
provider_slug: toolsmonk-com
slug: toolsmonk-com-domain-security
source_filename: toolsmonk-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: toolsmonk.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 17 11:17:24 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: toolsmonk.com\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 iodef \"mailto:support@toolsmonk.com\"\n  - 0 issue \"comodoca.com\"\n  - 0 issue \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issue \"sectigo.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - openai\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/toolsmonk-com/security/toolsmonk-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Tools
- PDF
- Image
- SEO
- Developers
- Free
---
