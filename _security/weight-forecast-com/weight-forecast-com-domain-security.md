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
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: weight-forecast.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ?all
  tls_rpt: false
  txt_verifications:
  - google
- bimi: false
  caa:
  - 0 issue "pki.goog"
  - 0 issue "letsencrypt.org"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: vercel.app
  mta_sts: false
  mx: 0
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 27 13:42:35 2027 GMT
  host: weight-forecast.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 29 11:46:09 2027 GMT
  host: node-log-weight-tennisappservicegmailcoms-projects.vercel.app
  hsts: true
  hsts_max_age: 15552000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Weight Forecast Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Weight Forecast, probed live across 2 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Weight Forecast
provider_slug: weight-forecast-com
slug: weight-forecast-com-domain-security
source_filename: weight-forecast-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: weight-forecast.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 27 13:42:35 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: node-log-weight-tennisappservicegmailcoms-projects.vercel.app\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 29 11:46:09 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\ndomains:\n- domain: weight-forecast.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ?all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: vercel.app\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"pki.goog\"\n  - 0 issue \"letsencrypt.org\"\
  \n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/weight-forecast-com/security/weight-forecast-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Health
- Fitness
- Data
- Forecast
---
