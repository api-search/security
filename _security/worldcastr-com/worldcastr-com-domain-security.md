---
api_specs:
- filename: worldcastr-com-auth-api-openapi.yml
  format: yaml
  label: Worldcastr Auth API
  slug: worldcastr-com-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/worldcastr-com/openapi/worldcastr-com-auth-api-openapi.yml
- filename: worldcastr-com-benchmarks-api-openapi.yml
  format: yaml
  label: Worldcastr Benchmarks API
  slug: worldcastr-com-benchmarks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/worldcastr-com/openapi/worldcastr-com-benchmarks-api-openapi.yml
- filename: worldcastr-com-data-api-openapi.yml
  format: yaml
  label: Worldcastr Data API
  slug: worldcastr-com-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/worldcastr-com/openapi/worldcastr-com-data-api-openapi.yml
- filename: worldcastr-com-data-readiness-api-openapi.yml
  format: yaml
  label: Worldcastr Data Readiness API
  slug: worldcastr-com-data-readiness-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/worldcastr-com/openapi/worldcastr-com-data-readiness-api-openapi.yml
- filename: worldcastr-com-forecasts-api-openapi.yml
  format: yaml
  label: Worldcastr Forecasts API
  slug: worldcastr-com-forecasts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/worldcastr-com/openapi/worldcastr-com-forecasts-api-openapi.yml
- filename: worldcastr-com-internal-api-openapi.yml
  format: yaml
  label: Worldcastr Internal API
  slug: worldcastr-com-internal-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/worldcastr-com/openapi/worldcastr-com-internal-api-openapi.yml
- filename: worldcastr-com-meta-api-openapi.yml
  format: yaml
  label: Worldcastr Meta API
  slug: worldcastr-com-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/worldcastr-com/openapi/worldcastr-com-meta-api-openapi.yml
- filename: worldcastr-com-permit-and-zoning-data-api-openapi.yml
  format: yaml
  label: Worldcastr Permit and zoning data API
  slug: worldcastr-com-permit-and-zoning-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/worldcastr-com/openapi/worldcastr-com-permit-and-zoning-data-api-openapi.yml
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
  domain: worldcastr.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - openai
hosts:
- cert_expires: Mar  9 21:29:49 2027 GMT
  host: worldcastr.com
  hsts: false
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
name: Worldcastr Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Worldcastr, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Worldcastr
provider_slug: worldcastr-com
slug: worldcastr-com-domain-security
source_filename: worldcastr-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: worldcastr.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  9 21:29:49 2027 GMT\n  hsts: false\ndomains:\n- domain: worldcastr.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - openai\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/worldcastr-com/security/worldcastr-com-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Real Estate
- Spatial Data
- Forecasting
---
