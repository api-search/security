---
api_specs:
- filename: budbee-box-api-openapi.yml
  format: yaml
  label: Budbee Box API
  slug: budbee-box-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/budbee/openapi/budbee-box-api-openapi.yml
- filename: budbee-boxes-api-openapi.yml
  format: yaml
  label: Budbee Boxes API
  slug: budbee-boxes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/budbee/openapi/budbee-boxes-api-openapi.yml
- filename: budbee-budbee-api-api-openapi.yml
  format: yaml
  label: Budbee Budbee API
  slug: budbee-budbee-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/budbee/openapi/budbee-budbee-api-api-openapi.yml
- filename: budbee-intervals-api-openapi.yml
  format: yaml
  label: Budbee Intervals API
  slug: budbee-intervals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/budbee/openapi/budbee-intervals-api-openapi.yml
- filename: budbee-multiple-api-openapi.yml
  format: yaml
  label: Budbee Multiple API
  slug: budbee-multiple-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/budbee/openapi/budbee-multiple-api-openapi.yml
- filename: budbee-postalcodes-api-openapi.yml
  format: yaml
  label: Budbee Postalcodes API
  slug: budbee-postalcodes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/budbee/openapi/budbee-postalcodes-api-openapi.yml
- filename: budbee-returns-api-openapi.yml
  format: yaml
  label: Budbee Returns API
  slug: budbee-returns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/budbee/openapi/budbee-returns-api-openapi.yml
- filename: budbee-users-api-openapi.yml
  format: yaml
  label: Budbee Users API
  slug: budbee-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/budbee/openapi/budbee-users-api-openapi.yml
- filename: budbee-webhooks-api-openapi.yml
  format: yaml
  label: Budbee Webhooks API
  slug: budbee-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/budbee/openapi/budbee-webhooks-api-openapi.yml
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
  domain: budbee.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - atlassian
  - google
  - microsoft
hosts:
- cert_expires: Feb 22 17:36:30 2027 GMT
  host: budbee.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 18 20:18:18 2027 GMT
  host: developer.budbee.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  2 20:22:39 2027 GMT
  host: api.budbee.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Budbee Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Budbee, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Budbee
provider_slug: budbee
slug: budbee-domain-security
source_filename: budbee-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: budbee.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 22 17:36:30 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: developer.budbee.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 18 20:18:18 2027 GMT\n  hsts: false\n- host: api.budbee.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  2 20:22:39 2027 GMT\n  hsts: null\ndomains:\n- domain: budbee.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - atlassian\n  - google\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/budbee/security/budbee-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Delivery
- Logistics
- E-Commerce
- Sustainability
---
