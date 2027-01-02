---
api_specs:
- filename: rewio-ru-analytics-api-openapi.yml
  format: yaml
  label: rewio-ru Analytics API
  slug: rewio-ru-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rewio-ru/openapi/rewio-ru-analytics-api-openapi.yml
- filename: rewio-ru-complaints-api-openapi.yml
  format: yaml
  label: rewio-ru Complaints API
  slug: rewio-ru-complaints-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rewio-ru/openapi/rewio-ru-complaints-api-openapi.yml
- filename: rewio-ru-folders-api-openapi.yml
  format: yaml
  label: rewio-ru Folders API
  slug: rewio-ru-folders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rewio-ru/openapi/rewio-ru-folders-api-openapi.yml
- filename: rewio-ru-health-api-openapi.yml
  format: yaml
  label: rewio-ru Health API
  slug: rewio-ru-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rewio-ru/openapi/rewio-ru-health-api-openapi.yml
- filename: rewio-ru-hidden-pinned-api-openapi.yml
  format: yaml
  label: rewio-ru hidden & pinned API
  slug: rewio-ru-hidden-pinned-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rewio-ru/openapi/rewio-ru-hidden-pinned-api-openapi.yml
- filename: rewio-ru-links-api-openapi.yml
  format: yaml
  label: rewio-ru Links API
  slug: rewio-ru-links-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rewio-ru/openapi/rewio-ru-links-api-openapi.yml
- filename: rewio-ru-objects-api-openapi.yml
  format: yaml
  label: rewio-ru Objects API
  slug: rewio-ru-objects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rewio-ru/openapi/rewio-ru-objects-api-openapi.yml
- filename: rewio-ru-replies-api-openapi.yml
  format: yaml
  label: rewio-ru Replies API
  slug: rewio-ru-replies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rewio-ru/openapi/rewio-ru-replies-api-openapi.yml
- filename: rewio-ru-reviews-api-openapi.yml
  format: yaml
  label: rewio-ru Reviews API
  slug: rewio-ru-reviews-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rewio-ru/openapi/rewio-ru-reviews-api-openapi.yml
- filename: rewio-ru-sources-api-openapi.yml
  format: yaml
  label: rewio-ru Sources API
  slug: rewio-ru-sources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rewio-ru/openapi/rewio-ru-sources-api-openapi.yml
- filename: rewio-ru-support-api-openapi.yml
  format: yaml
  label: rewio-ru Support API
  slug: rewio-ru-support-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rewio-ru/openapi/rewio-ru-support-api-openapi.yml
- filename: rewio-ru-webhooks-api-openapi.yml
  format: yaml
  label: rewio-ru Webhooks API
  slug: rewio-ru-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rewio-ru/openapi/rewio-ru-webhooks-api-openapi.yml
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
  domain: rewio.ru
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 26 08:11:56 2027 GMT
  host: rewio.ru
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 17 04:34:08 2027 GMT
  host: docs.rewio.ru
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 18 22:05:18 2027 GMT
  host: api.rewio.ru
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: rewio-ru Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for rewio-ru, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: rewio-ru
provider_slug: rewio-ru
slug: rewio-ru-domain-security
source_filename: rewio-ru-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: rewio.ru\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 26 08:11:56 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.rewio.ru\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 17 04:34:08 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.rewio.ru\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 18 22:05:18 2027 GMT\n  hsts: null\ndomains:\n- domain: rewio.ru\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/rewio-ru/security/rewio-ru-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Reviews
- Aggregation
- Russian
- Maps
---
