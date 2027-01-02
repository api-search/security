---
api_specs:
- filename: genlogs-alerts-api-openapi.yml
  format: yaml
  label: GenLogs Alerts API
  slug: genlogs-alerts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/genlogs/openapi/genlogs-alerts-api-openapi.yml
- filename: genlogs-auth-api-openapi.yml
  format: yaml
  label: GenLogs Auth API
  slug: genlogs-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/genlogs/openapi/genlogs-auth-api-openapi.yml
- filename: genlogs-carrier-api-openapi.yml
  format: yaml
  label: GenLogs Carrier API
  slug: genlogs-carrier-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/genlogs/openapi/genlogs-carrier-api-openapi.yml
- filename: genlogs-carrier-vetting-api-openapi.yml
  format: yaml
  label: GenLogs Carrier Vetting API
  slug: genlogs-carrier-vetting-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/genlogs/openapi/genlogs-carrier-vetting-api-openapi.yml
- filename: genlogs-compliance-rules-api-openapi.yml
  format: yaml
  label: GenLogs Compliance Rules API
  slug: genlogs-compliance-rules-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/genlogs/openapi/genlogs-compliance-rules-api-openapi.yml
- filename: genlogs-facilities-api-openapi.yml
  format: yaml
  label: GenLogs Facilities API
  slug: genlogs-facilities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/genlogs/openapi/genlogs-facilities-api-openapi.yml
- filename: genlogs-mismatch-alerts-api-openapi.yml
  format: yaml
  label: GenLogs Mismatch alerts API
  slug: genlogs-mismatch-alerts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/genlogs/openapi/genlogs-mismatch-alerts-api-openapi.yml
- filename: genlogs-onboarded-carriers-api-openapi.yml
  format: yaml
  label: GenLogs Onboarded Carriers API
  slug: genlogs-onboarded-carriers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/genlogs/openapi/genlogs-onboarded-carriers-api-openapi.yml
- filename: genlogs-shipper-api-openapi.yml
  format: yaml
  label: GenLogs Shipper API
  slug: genlogs-shipper-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/genlogs/openapi/genlogs-shipper-api-openapi.yml
- filename: genlogs-webhook-alerts-api-openapi.yml
  format: yaml
  label: GenLogs Webhook Alerts API
  slug: genlogs-webhook-alerts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/genlogs/openapi/genlogs-webhook-alerts-api-openapi.yml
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
  domain: genlogs.io
  mta_sts: true
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - google
  - slack
hosts:
- cert_expires: Feb  7 00:37:46 2027 GMT
  host: www.genlogs.io
  hsts: true
  hsts_max_age: 15552000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 21 21:54:30 2027 GMT
  host: docs.genlogs.io
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Mar 16 23:59:59 2027 GMT
  host: api.genlogs.io
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: GenLogs Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for GenLogs, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: GenLogs
provider_slug: genlogs
slug: genlogs-domain-security
source_filename: genlogs-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.genlogs.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  7 00:37:46 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\n- host: docs.genlogs.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 21 21:54:30 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.genlogs.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 16 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: genlogs.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - google\n  - slack\n  mx: 5\n  null_mx: false\n  mta_sts: true\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n\
  \  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/genlogs/security/genlogs-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Logistics
- Freight
- Trucking
- Supply Chain
- Carrier Intelligence
- Fleet Management
- Transportation
- Insurance
- Fraud Prevention
- Webhook
- Geospatial
---
