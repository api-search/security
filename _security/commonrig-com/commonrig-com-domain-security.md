---
api_specs:
- filename: commonrig-com-a2a-api-openapi.yml
  format: yaml
  label: CommonRig A2a API
  slug: commonrig-com-a2a-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/commonrig-com/openapi/commonrig-com-a2a-api-openapi.yml
- filename: commonrig-com-beacon-api-openapi.yml
  format: yaml
  label: CommonRig Beacon API
  slug: commonrig-com-beacon-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/commonrig-com/openapi/commonrig-com-beacon-api-openapi.yml
- filename: commonrig-com-buy-api-openapi.yml
  format: yaml
  label: CommonRig Buy API
  slug: commonrig-com-buy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/commonrig-com/openapi/commonrig-com-buy-api-openapi.yml
- filename: commonrig-com-check-api-openapi.yml
  format: yaml
  label: CommonRig Check API
  slug: commonrig-com-check-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/commonrig-com/openapi/commonrig-com-check-api-openapi.yml
- filename: commonrig-com-checkout-api-openapi.yml
  format: yaml
  label: CommonRig Checkout API
  slug: commonrig-com-checkout-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/commonrig-com/openapi/commonrig-com-checkout-api-openapi.yml
- filename: commonrig-com-commonrig-store-api-openapi.yml
  format: yaml
  label: CommonRig CommonRig Store API
  slug: commonrig-com-commonrig-store-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/commonrig-com/openapi/commonrig-com-commonrig-store-api-openapi.yml
- filename: commonrig-com-doctor-api-openapi.yml
  format: yaml
  label: CommonRig Doctor API
  slug: commonrig-com-doctor-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/commonrig-com/openapi/commonrig-com-doctor-api-openapi.yml
- filename: commonrig-com-kit-api-openapi.yml
  format: yaml
  label: CommonRig Kit API
  slug: commonrig-com-kit-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/commonrig-com/openapi/commonrig-com-kit-api-openapi.yml
- filename: commonrig-com-licence-api-openapi.yml
  format: yaml
  label: CommonRig Licence API
  slug: commonrig-com-licence-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/commonrig-com/openapi/commonrig-com-licence-api-openapi.yml
- filename: commonrig-com-sample-api-openapi.yml
  format: yaml
  label: CommonRig Sample API
  slug: commonrig-com-sample-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/commonrig-com/openapi/commonrig-com-sample-api-openapi.yml
- filename: commonrig-com-score-api-openapi.yml
  format: yaml
  label: CommonRig Score API
  slug: commonrig-com-score-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/commonrig-com/openapi/commonrig-com-score-api-openapi.yml
- filename: commonrig-com-stats-api-openapi.yml
  format: yaml
  label: CommonRig Stats API
  slug: commonrig-com-stats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/commonrig-com/openapi/commonrig-com-stats-api-openapi.yml
- filename: commonrig-com-updates-api-openapi.yml
  format: yaml
  label: CommonRig Updates API
  slug: commonrig-com-updates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/commonrig-com/openapi/commonrig-com-updates-api-openapi.yml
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
  domain: commonrig.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: true
  txt_verifications:
  - google
  - microsoft
hosts:
- cert_expires: Feb 28 18:25:05 2027 GMT
  host: commonrig.com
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
name: CommonRig Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for CommonRig, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: CommonRig
provider_slug: commonrig-com
slug: commonrig-com-domain-security
source_filename: commonrig-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: commonrig.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 28 18:25:05 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: commonrig.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/commonrig-com/security/commonrig-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- AI Agents
- Claude Code
- Codex
- Developer Tools
- Agent Rules
- Agent Skills
- Coding Agents
- x402
---
