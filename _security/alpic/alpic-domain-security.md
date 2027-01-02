---
api_specs:
- filename: alpic-analytics-api-openapi.yml
  format: yaml
  label: Alpic Analytics API
  slug: alpic-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alpic/openapi/alpic-analytics-api-openapi.yml
- filename: alpic-beacon-api-openapi.yml
  format: yaml
  label: Alpic Beacon API
  slug: alpic-beacon-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alpic/openapi/alpic-beacon-api-openapi.yml
- filename: alpic-deployments-api-openapi.yml
  format: yaml
  label: Alpic Deployments API
  slug: alpic-deployments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alpic/openapi/alpic-deployments-api-openapi.yml
- filename: alpic-distribution-api-openapi.yml
  format: yaml
  label: Alpic Distribution API
  slug: alpic-distribution-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alpic/openapi/alpic-distribution-api-openapi.yml
- filename: alpic-environments-api-openapi.yml
  format: yaml
  label: Alpic Environments API
  slug: alpic-environments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alpic/openapi/alpic-environments-api-openapi.yml
- filename: alpic-projects-api-openapi.yml
  format: yaml
  label: Alpic Projects API
  slug: alpic-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alpic/openapi/alpic-projects-api-openapi.yml
- filename: alpic-teams-api-openapi.yml
  format: yaml
  label: Alpic Teams API
  slug: alpic-teams-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alpic/openapi/alpic-teams-api-openapi.yml
- filename: alpic-tunnels-api-openapi.yml
  format: yaml
  label: Alpic Tunnels API
  slug: alpic-tunnels-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alpic/openapi/alpic-tunnels-api-openapi.yml
- filename: alpic-insights-api-openapi.yml
  format: yaml
  label: Alpic Insights API
  slug: alpic-insights-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alpic/openapi/alpic-insights-api-openapi.yml
- filename: alpic-submissions-api-openapi.yml
  format: yaml
  label: Alpic Submissions API
  slug: alpic-submissions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alpic/openapi/alpic-submissions-api-openapi.yml
- filename: alpic-telemetry-api-openapi.yml
  format: yaml
  label: Alpic Telemetry API
  slug: alpic-telemetry-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alpic/openapi/alpic-telemetry-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "amazon.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  - 0 issue "sectigo.com"
  - 0 issuewild "amazon.com"
  - 0 issuewild "letsencrypt.org"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: alpic.ai
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - stripe
hosts:
- cert_expires: Feb 23 06:51:25 2027 GMT
  host: alpic.ai
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 31 17:11:45 2027 GMT
  host: docs.alpic.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Apr 26 23:59:59 2027 GMT
  host: api.alpic.ai
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Alpic Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Alpic, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Alpic
provider_slug: alpic
slug: alpic-domain-security
source_filename: alpic-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: alpic.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 23 06:51:25 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.alpic.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 31 17:11:45 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.alpic.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 26 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: alpic.ai\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"amazon.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  - 0 issue \"sectigo.com\"\n  - 0 issuewild \"amazon.com\"\n  - 0 issuewild \"letsencrypt.org\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - stripe\n  mx: 2\n  null_mx: false\n\
  \  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/alpic/security/alpic-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Artificial Intelligence
- MCP
- Cloud Platform
- Developer Tools
- Deployment
- ChatGPT Apps
- AI Agents
- Platform-as-a-Service
---
