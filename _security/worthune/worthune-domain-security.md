---
api_specs:
- filename: worthune-book-scan-api-openapi.yml
  format: yaml
  label: Worthune Book Scan API
  slug: worthune-book-scan-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/worthune/openapi/worthune-book-scan-api-openapi.yml
- filename: worthune-decisions-api-openapi.yml
  format: yaml
  label: Worthune Decisions API
  slug: worthune-decisions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/worthune/openapi/worthune-decisions-api-openapi.yml
- filename: worthune-embed-tokens-api-openapi.yml
  format: yaml
  label: Worthune Embed Tokens API
  slug: worthune-embed-tokens-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/worthune/openapi/worthune-embed-tokens-api-openapi.yml
- filename: worthune-evals-api-openapi.yml
  format: yaml
  label: Worthune Evals API
  slug: worthune-evals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/worthune/openapi/worthune-evals-api-openapi.yml
- filename: worthune-grade-api-openapi.yml
  format: yaml
  label: Worthune Grade API
  slug: worthune-grade-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/worthune/openapi/worthune-grade-api-openapi.yml
- filename: worthune-households-api-openapi.yml
  format: yaml
  label: Worthune Households API
  slug: worthune-households-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/worthune/openapi/worthune-households-api-openapi.yml
- filename: worthune-models-api-openapi.yml
  format: yaml
  label: Worthune Models API
  slug: worthune-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/worthune/openapi/worthune-models-api-openapi.yml
- filename: worthune-openapi-json-api-openapi.yml
  format: yaml
  label: Worthune Openapi.json API
  slug: worthune-openapi-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/worthune/openapi/worthune-openapi-json-api-openapi.yml
- filename: worthune-project-api-openapi.yml
  format: yaml
  label: Worthune Project API
  slug: worthune-project-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/worthune/openapi/worthune-project-api-openapi.yml
- filename: worthune-records-api-openapi.yml
  format: yaml
  label: Worthune Records API
  slug: worthune-records-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/worthune/openapi/worthune-records-api-openapi.yml
- filename: worthune-telemetry-api-openapi.yml
  format: yaml
  label: Worthune Telemetry API
  slug: worthune-telemetry-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/worthune/openapi/worthune-telemetry-api-openapi.yml
- filename: worthune-verify-api-openapi.yml
  format: yaml
  label: Worthune Verify API
  slug: worthune-verify-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/worthune/openapi/worthune-verify-api-openapi.yml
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
  domain: worthune.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 28 05:31:02 2027 GMT
  host: worthune.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Worthune Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Worthune, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC absent.'
provider_name: Worthune
provider_slug: worthune
slug: worthune-domain-security
source_filename: worthune-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: worthune.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 28 05:31:02 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: worthune.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/worthune/security/worthune-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC
tags:
- Company
- Finance
- WealthTech
- Platform
---
