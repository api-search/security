---
api_specs:
- filename: ubicquia-authcheck-api-openapi.yml
  format: yaml
  label: Ubicquia Auth Check API
  slug: ubicquia-authcheck-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ubicquia/openapi/ubicquia-authcheck-api-openapi.yml
- filename: ubicquia-customer-detail-api-openapi.yml
  format: yaml
  label: Ubicquia Customer Detail API
  slug: ubicquia-customer-detail-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ubicquia/openapi/ubicquia-customer-detail-api-openapi.yml
- filename: ubicquia-fulfillment-details-api-openapi.yml
  format: yaml
  label: Ubicquia Fulfillment Details API
  slug: ubicquia-fulfillment-details-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ubicquia/openapi/ubicquia-fulfillment-details-api-openapi.yml
- filename: ubicquia-iccid-master-api-openapi.yml
  format: yaml
  label: Ubicquia ICCID Master API
  slug: ubicquia-iccid-master-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ubicquia/openapi/ubicquia-iccid-master-api-openapi.yml
- filename: ubicquia-sales-order-api-openapi.yml
  format: yaml
  label: Ubicquia Sales Order API
  slug: ubicquia-sales-order-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ubicquia/openapi/ubicquia-sales-order-api-openapi.yml
- filename: ubicquia-serial-number-api-openapi.yml
  format: yaml
  label: Ubicquia Serial Number API
  slug: ubicquia-serial-number-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ubicquia/openapi/ubicquia-serial-number-api-openapi.yml
- filename: ubicquia-transformer-details-api-openapi.yml
  format: yaml
  label: Ubicquia Transformer Details API
  slug: ubicquia-transformer-details-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ubicquia/openapi/ubicquia-transformer-details-api-openapi.yml
- filename: ubicquia-user-api-openapi.yml
  format: yaml
  label: Ubicquia User API
  slug: ubicquia-user-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ubicquia/openapi/ubicquia-user-api-openapi.yml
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
  domain: ubicquia.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - atlassian
  - google
  - slack
hosts:
- cert_expires: May 28 04:53:16 2027 GMT
  host: www.ubicquia.com
  hsts: null
  https: true
  https_record:
    alpn:
    - h2
    - h3
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Mar 18 23:59:59 2027 GMT
  host: config.api.ubicquia.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Ubicquia Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Ubicquia, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Ubicquia
provider_slug: ubicquia
slug: ubicquia-domain-security
source_filename: ubicquia-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.ubicquia.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    - h3\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 28 04:53:16 2027 GMT\n  hsts: null\n- host: config.api.ubicquia.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 18 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: ubicquia.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - google\n  - slack\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/ubicquia/security/ubicquia-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Smart Cities
- IoT
- Energy
- Utilities
- Electric Grid
- Streetlights
- Public Safety
- Infrastructure
- Sensors
- Edge AI
- Transformer Monitoring
---
