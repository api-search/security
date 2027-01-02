---
api_specs:
- filename: roamzy-io-anon-session-api-openapi.yml
  format: yaml
  label: Roamzy Anon Session API
  slug: roamzy-io-anon-session-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/roamzy-io/openapi/roamzy-io-anon-session-api-openapi.yml
- filename: roamzy-io-catalog-api-openapi.yml
  format: yaml
  label: Roamzy Catalog API
  slug: roamzy-io-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/roamzy-io/openapi/roamzy-io-catalog-api-openapi.yml
- filename: roamzy-io-claim-api-openapi.yml
  format: yaml
  label: Roamzy Claim API
  slug: roamzy-io-claim-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/roamzy-io/openapi/roamzy-io-claim-api-openapi.yml
- filename: roamzy-io-compatible-devices-json-api-openapi.yml
  format: yaml
  label: Roamzy Compatible Devices.json API
  slug: roamzy-io-compatible-devices-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/roamzy-io/openapi/roamzy-io-compatible-devices-json-api-openapi.yml
- filename: roamzy-io-countries-api-openapi.yml
  format: yaml
  label: Roamzy Countries API
  slug: roamzy-io-countries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/roamzy-io/openapi/roamzy-io-countries-api-openapi.yml
- filename: roamzy-io-esims-api-openapi.yml
  format: yaml
  label: Roamzy Esims API
  slug: roamzy-io-esims-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/roamzy-io/openapi/roamzy-io-esims-api-openapi.yml
- filename: roamzy-io-estimate-api-openapi.yml
  format: yaml
  label: Roamzy Estimate API
  slug: roamzy-io-estimate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/roamzy-io/openapi/roamzy-io-estimate-api-openapi.yml
- filename: roamzy-io-faq-json-api-openapi.yml
  format: yaml
  label: Roamzy Faq.json API
  slug: roamzy-io-faq-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/roamzy-io/openapi/roamzy-io-faq-json-api-openapi.yml
- filename: roamzy-io-health-api-openapi.yml
  format: yaml
  label: Roamzy Health API
  slug: roamzy-io-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/roamzy-io/openapi/roamzy-io-health-api-openapi.yml
- filename: roamzy-io-me-api-openapi.yml
  format: yaml
  label: Roamzy Me API
  slug: roamzy-io-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/roamzy-io/openapi/roamzy-io-me-api-openapi.yml
- filename: roamzy-io-orders-api-openapi.yml
  format: yaml
  label: Roamzy Orders API
  slug: roamzy-io-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/roamzy-io/openapi/roamzy-io-orders-api-openapi.yml
- filename: roamzy-io-payment-options-api-openapi.yml
  format: yaml
  label: Roamzy Payment Options API
  slug: roamzy-io-payment-options-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/roamzy-io/openapi/roamzy-io-payment-options-api-openapi.yml
- filename: roamzy-io-referral-api-openapi.yml
  format: yaml
  label: Roamzy Referral API
  slug: roamzy-io-referral-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/roamzy-io/openapi/roamzy-io-referral-api-openapi.yml
- filename: roamzy-io-status-api-openapi.yml
  format: yaml
  label: Roamzy Status API
  slug: roamzy-io-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/roamzy-io/openapi/roamzy-io-status-api-openapi.yml
- filename: roamzy-io-support-api-openapi.yml
  format: yaml
  label: Roamzy Support API
  slug: roamzy-io-support-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/roamzy-io/openapi/roamzy-io-support-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    agents: []
    checked: '2026-12-17'
    index:
    - alpn:
      - mcp
      target: roamzy.io
    published: true
  dnssec: true
  dnssec_validated: true
  domain: roamzy.io
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 25 22:06:47 2027 GMT
  host: roamzy.io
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
name: Roamzy Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Roamzy, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: Roamzy
provider_slug: roamzy-io
slug: roamzy-io-domain-security
source_filename: roamzy-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: roamzy.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 25 22:06:47 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: roamzy.io\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: true\n    index:\n    - target: roamzy.io\n      alpn:\n      - mcp\n    agents: []\n"
source_yaml_url: https://artifacts.apis.io/roamzy-io/security/roamzy-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- eSIM
- Telecommunications
- Travel
- IoT
- Data
---
