---
api_specs:
- filename: predictionmcp-com-feedback-api-openapi.yml
  format: yaml
  label: Prediction MCP Feedback API
  slug: predictionmcp-com-feedback-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/predictionmcp-com/openapi/predictionmcp-com-feedback-api-openapi.yml
- filename: predictionmcp-com-google-news-api-openapi.yml
  format: yaml
  label: Prediction MCP Google News API
  slug: predictionmcp-com-google-news-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/predictionmcp-com/openapi/predictionmcp-com-google-news-api-openapi.yml
- filename: predictionmcp-com-prediction-api-openapi.yml
  format: yaml
  label: Prediction MCP Prediction API
  slug: predictionmcp-com-prediction-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/predictionmcp-com/openapi/predictionmcp-com-prediction-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-16'
    published: false
  dnssec: true
  domain: predictionmcp.com
  spf: true
hosts:
- cert_expires: Mar  4 02:59:26 2027 GMT
  host: predictionmcp.com
  hsts: true
  hsts_max_age: 15552000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Prediction MCP Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Prediction MCP, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Prediction MCP
provider_slug: predictionmcp-com
slug: predictionmcp-com-domain-security
source_filename: predictionmcp-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-16'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: predictionmcp.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  4 02:59:26 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\ndomains:\n- domain: predictionmcp.com\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-16'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/predictionmcp-com/security/predictionmcp-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Prediction-Market
- AI Agents
- MCP Server
- Forecasting
---
