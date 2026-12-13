---
api_specs:
- filename: weight-forecast-com-auth-api-openapi.yml
  format: yaml
  label: Weight Forecast Auth API
  slug: weight-forecast-com-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/weight-forecast-com/openapi/weight-forecast-com-auth-api-openapi.yml
- filename: weight-forecast-com-food-items-api-openapi.yml
  format: yaml
  label: Weight Forecast Food Items API
  slug: weight-forecast-com-food-items-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/weight-forecast-com/openapi/weight-forecast-com-food-items-api-openapi.yml
- filename: weight-forecast-com-health-api-openapi.yml
  format: yaml
  label: Weight Forecast Health API
  slug: weight-forecast-com-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/weight-forecast-com/openapi/weight-forecast-com-health-api-openapi.yml
- filename: weight-forecast-com-mcp-api-openapi.yml
  format: yaml
  label: Weight Forecast MCP API
  slug: weight-forecast-com-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/weight-forecast-com/openapi/weight-forecast-com-mcp-api-openapi.yml
- filename: weight-forecast-com-weight-entries-api-openapi.yml
  format: yaml
  label: Weight Forecast Weight Entries API
  slug: weight-forecast-com-weight-entries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/weight-forecast-com/openapi/weight-forecast-com-weight-entries-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-11-28'
    published: false
  dnssec: false
  domain: weight-forecast.com
  spf: true
hosts:
- cert_expires: Jan 27 13:42:35 2027 GMT
  host: weight-forecast.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Weight Forecast Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Weight Forecast, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Weight Forecast
provider_slug: weight-forecast-com
slug: weight-forecast-com-domain-security
source_filename: weight-forecast-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-28'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: weight-forecast.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 27 13:42:35 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: weight-forecast.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-11-28'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/weight-forecast-com/security/weight-forecast-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Health
- Fitness
- Data
- Forecast
---
