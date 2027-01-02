---
api_specs:
- filename: creativeforesight-io-catalog-api-openapi.yml
  format: yaml
  label: Creative Foresight Catalog API
  slug: creativeforesight-io-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/creativeforesight-io/openapi/creativeforesight-io-catalog-api-openapi.yml
- filename: creativeforesight-io-diagnostics-api-openapi.yml
  format: yaml
  label: Creative Foresight Diagnostics API
  slug: creativeforesight-io-diagnostics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/creativeforesight-io/openapi/creativeforesight-io-diagnostics-api-openapi.yml
- filename: creativeforesight-io-flows-api-openapi.yml
  format: yaml
  label: Creative Foresight Flows API
  slug: creativeforesight-io-flows-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/creativeforesight-io/openapi/creativeforesight-io-flows-api-openapi.yml
- filename: creativeforesight-io-insights-api-openapi.yml
  format: yaml
  label: Creative Foresight Insights API
  slug: creativeforesight-io-insights-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/creativeforesight-io/openapi/creativeforesight-io-insights-api-openapi.yml
- filename: creativeforesight-io-keys-api-openapi.yml
  format: yaml
  label: Creative Foresight Keys API
  slug: creativeforesight-io-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/creativeforesight-io/openapi/creativeforesight-io-keys-api-openapi.yml
- filename: creativeforesight-io-observations-api-openapi.yml
  format: yaml
  label: Creative Foresight Observations API
  slug: creativeforesight-io-observations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/creativeforesight-io/openapi/creativeforesight-io-observations-api-openapi.yml
- filename: creativeforesight-io-signals-api-openapi.yml
  format: yaml
  label: Creative Foresight Signals API
  slug: creativeforesight-io-signals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/creativeforesight-io/openapi/creativeforesight-io-signals-api-openapi.yml
- filename: creativeforesight-io-signing-api-openapi.yml
  format: yaml
  label: Creative Foresight Signing API
  slug: creativeforesight-io-signing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/creativeforesight-io/openapi/creativeforesight-io-signing-api-openapi.yml
- filename: creativeforesight-io-signup-api-openapi.yml
  format: yaml
  label: Creative Foresight Signup API
  slug: creativeforesight-io-signup-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/creativeforesight-io/openapi/creativeforesight-io-signup-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-24'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: creativeforesight.io
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 30 22:47:29 2027 GMT
  host: creativeforesight.io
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
name: Creative Foresight Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Creative Foresight, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Creative Foresight
provider_slug: creativeforesight-io
slug: creativeforesight-io-domain-security
source_filename: creativeforesight-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: creativeforesight.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 30 22:47:29 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: creativeforesight.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/creativeforesight-io/security/creativeforesight-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Economic Data
- Time Series
- Statistics
- Financial Data
- MCP
- x402
- Agents
- E-Signature
---
