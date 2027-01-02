---
api_specs:
- filename: audivo-dev-account-api-openapi.yml
  format: yaml
  label: audivo-dev Account API
  slug: audivo-dev-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/audivo-dev/openapi/audivo-dev-account-api-openapi.yml
- filename: audivo-dev-api-keys-api-openapi.yml
  format: yaml
  label: audivo-dev API Keys API
  slug: audivo-dev-api-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/audivo-dev/openapi/audivo-dev-api-keys-api-openapi.yml
- filename: audivo-dev-billing-api-openapi.yml
  format: yaml
  label: audivo-dev Billing API
  slug: audivo-dev-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/audivo-dev/openapi/audivo-dev-billing-api-openapi.yml
- filename: audivo-dev-catalog-api-openapi.yml
  format: yaml
  label: audivo-dev Catalog API
  slug: audivo-dev-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/audivo-dev/openapi/audivo-dev-catalog-api-openapi.yml
- filename: audivo-dev-connected-apps-api-openapi.yml
  format: yaml
  label: audivo-dev Connected Apps API
  slug: audivo-dev-connected-apps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/audivo-dev/openapi/audivo-dev-connected-apps-api-openapi.yml
- filename: audivo-dev-data-api-openapi.yml
  format: yaml
  label: audivo-dev Data API
  slug: audivo-dev-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/audivo-dev/openapi/audivo-dev-data-api-openapi.yml
- filename: audivo-dev-groups-api-openapi.yml
  format: yaml
  label: audivo-dev Groups API
  slug: audivo-dev-groups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/audivo-dev/openapi/audivo-dev-groups-api-openapi.yml
- filename: audivo-dev-quotes-api-openapi.yml
  format: yaml
  label: audivo-dev Quotes API
  slug: audivo-dev-quotes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/audivo-dev/openapi/audivo-dev-quotes-api-openapi.yml
- filename: audivo-dev-session-api-openapi.yml
  format: yaml
  label: audivo-dev Session API
  slug: audivo-dev-session-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/audivo-dev/openapi/audivo-dev-session-api-openapi.yml
- filename: audivo-dev-transcripts-api-openapi.yml
  format: yaml
  label: audivo-dev Transcripts API
  slug: audivo-dev-transcripts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/audivo-dev/openapi/audivo-dev-transcripts-api-openapi.yml
- filename: audivo-dev-uploads-api-openapi.yml
  format: yaml
  label: audivo-dev Uploads API
  slug: audivo-dev-uploads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/audivo-dev/openapi/audivo-dev-uploads-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: audivo.dev
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 14 16:32:20 2027 GMT
  host: audivo.dev
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 11 22:09:25 2027 GMT
  host: docs.audivo.dev
  hsts: true
  hsts_max_age: 63072000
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
- host: api.audivo.dev
  https: false
  https_record:
    present: false
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: audivo-dev Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for audivo-dev, probed live across 3 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: audivo-dev
provider_slug: audivo-dev
slug: audivo-dev-domain-security
source_filename: audivo-dev-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: audivo.dev\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 14 16:32:20 2027 GMT\n  hsts: null\n- host: docs.audivo.dev\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 11 22:09:25 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.audivo.dev\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: audivo.dev\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/audivo-dev/security/audivo-dev-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Company
- Podcasts
- Transcripts
- Audio
---
