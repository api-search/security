---
api_specs:
- filename: papersmcp-com-biomed-api-openapi.yml
  format: yaml
  label: Papers MCP Biomed API
  slug: papersmcp-com-biomed-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/papersmcp-com/openapi/papersmcp-com-biomed-api-openapi.yml
- filename: papersmcp-com-feedback-api-openapi.yml
  format: yaml
  label: Papers MCP Feedback API
  slug: papersmcp-com-feedback-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/papersmcp-com/openapi/papersmcp-com-feedback-api-openapi.yml
- filename: papersmcp-com-papers-api-openapi.yml
  format: yaml
  label: Papers MCP Papers API
  slug: papersmcp-com-papers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/papersmcp-com/openapi/papersmcp-com-papers-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-16'
    published: false
  dnssec: true
  domain: papersmcp.com
  spf: true
hosts:
- cert_expires: Mar  4 02:59:28 2027 GMT
  host: papersmcp.com
  hsts: true
  hsts_max_age: 15552000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Papers MCP Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Papers MCP, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Papers MCP
provider_slug: papersmcp-com
slug: papersmcp-com-domain-security
source_filename: papersmcp-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-16'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: papersmcp.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  4 02:59:28 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\ndomains:\n- domain: papersmcp.com\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-16'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/papersmcp-com/security/papersmcp-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Research
- Academic
- Artificial Intelligence
- Data
---
