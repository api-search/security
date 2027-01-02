---
api_specs:
- filename: adjust-cost-api-openapi.yml
  format: yaml
  label: Adjust Cost API
  slug: adjust-cost-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adjust/openapi/adjust-cost-api-openapi.yml
- filename: adjust-dashboard-api-openapi.yml
  format: yaml
  label: Adjust Dashboard API
  slug: adjust-dashboard-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adjust/openapi/adjust-dashboard-api-openapi.yml
- filename: adjust-device-service-api-openapi.yml
  format: yaml
  label: Adjust Device Service API
  slug: adjust-device-service-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adjust/openapi/adjust-device-service-api-openapi.yml
- filename: adjust-public-api-openapi.yml
  format: yaml
  label: Adjust Public API
  slug: adjust-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adjust/openapi/adjust-public-api-openapi.yml
- filename: adjust-reports-service-api-openapi.yml
  format: yaml
  label: Adjust Reports Service API
  slug: adjust-reports-service-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adjust/openapi/adjust-reports-service-api-openapi.yml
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
  domain: adjust.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - atlassian
  - microsoft
  - miro
  - openai
hosts:
- cert_expires: Feb 19 06:14:13 2027 GMT
  host: www.adjust.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Apr  2 23:59:59 2027 GMT
  host: dev.adjust.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Apr  2 23:59:59 2027 GMT
  host: api.adjust.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Adjust Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Adjust, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Adjust
provider_slug: adjust
slug: adjust-domain-security
source_filename: adjust-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.adjust.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 19 06:14:13 2027 GMT\n  hsts: null\n- host: dev.adjust.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr  2 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.adjust.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr  2 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: adjust.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - atlassian\n  - microsoft\n  - miro\n  - openai\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/adjust/security/adjust-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Measurements
- Analytics
- Attribution
- Deep Linking
- Fraud Prevention
- Mobile Marketing
- Gaming
---
