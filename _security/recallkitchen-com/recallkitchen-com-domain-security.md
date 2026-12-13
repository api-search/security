---
api_specs:
- filename: recallkitchen-com-mcp-api-openapi.yml
  format: yaml
  label: Recall Kitchen MCP API
  slug: recallkitchen-com-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/recallkitchen-com/openapi/recallkitchen-com-mcp-api-openapi.yml
- filename: recallkitchen-com-recalls-api-openapi.yml
  format: yaml
  label: Recall Kitchen Recalls API
  slug: recallkitchen-com-recalls-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/recallkitchen-com/openapi/recallkitchen-com-recalls-api-openapi.yml
- filename: recallkitchen-com-scan-api-openapi.yml
  format: yaml
  label: Recall Kitchen Scan API
  slug: recallkitchen-com-scan-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/recallkitchen-com/openapi/recallkitchen-com-scan-api-openapi.yml
- filename: recallkitchen-com-search-api-openapi.yml
  format: yaml
  label: Recall Kitchen Search API
  slug: recallkitchen-com-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/recallkitchen-com/openapi/recallkitchen-com-search-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-11-22'
    published: false
  dnssec: false
  domain: recallkitchen.com
  spf: true
hosts:
- cert_expires: Jan 30 15:12:06 2027 GMT
  host: recallkitchen.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Recall Kitchen Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Recall Kitchen, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Recall Kitchen
provider_slug: recallkitchen-com
slug: recallkitchen-com-domain-security
source_filename: recallkitchen-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-22'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: recallkitchen.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 30 15:12:06 2027 GMT\n  hsts: false\ndomains:\n- domain: recallkitchen.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: false\n  dns_aid:\n    checked: '2026-11-22'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/recallkitchen-com/security/recallkitchen-com-domain-security.yml
summary_line: TLSv1.3
tags:
- Company
- Recall
- Alerts
- Food Safety
---
