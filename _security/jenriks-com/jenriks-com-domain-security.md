---
api_specs:
- filename: jenriks-com-content-api-openapi.yml
  format: yaml
  label: JENRIKS Content API
  slug: jenriks-com-content-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jenriks-com/openapi/jenriks-com-content-api-openapi.yml
- filename: jenriks-com-discovery-documents-api-openapi.yml
  format: yaml
  label: JENRIKS Discovery documents API
  slug: jenriks-com-discovery-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jenriks-com/openapi/jenriks-com-discovery-documents-api-openapi.yml
- filename: jenriks-com-mcp-api-openapi.yml
  format: yaml
  label: JENRIKS MCP API
  slug: jenriks-com-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jenriks-com/openapi/jenriks-com-mcp-api-openapi.yml
- filename: jenriks-com-nlweb-api-openapi.yml
  format: yaml
  label: JENRIKS NL Web API
  slug: jenriks-com-nlweb-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jenriks-com/openapi/jenriks-com-nlweb-api-openapi.yml
- filename: jenriks-com-photos-api-openapi.yml
  format: yaml
  label: JENRIKS Photos API
  slug: jenriks-com-photos-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jenriks-com/openapi/jenriks-com-photos-api-openapi.yml
- filename: jenriks-com-site-api-openapi.yml
  format: yaml
  label: JENRIKS Site API
  slug: jenriks-com-site-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jenriks-com/openapi/jenriks-com-site-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: jenriks.com
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 20 04:49:52 2027 GMT
  host: jenriks.com
  hsts: true
  hsts_max_age: 31536000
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
name: JENRIKS Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for JENRIKS, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF absent, DMARC absent.'
provider_name: JENRIKS
provider_slug: jenriks-com
slug: jenriks-com-domain-security
source_filename: jenriks-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: jenriks.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 20 04:49:52 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: jenriks.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/jenriks-com/security/jenriks-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC
tags:
- Photography
- Blog
- Media
- Community
---
