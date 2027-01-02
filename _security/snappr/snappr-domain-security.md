---
api_specs:
- filename: snappr-availability-api-openapi.yml
  format: yaml
  label: Snappr Availability API
  slug: snappr-availability-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/snappr/openapi/snappr-availability-api-openapi.yml
- filename: snappr-bookings-api-openapi.yml
  format: yaml
  label: Snappr Bookings API
  slug: snappr-bookings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/snappr/openapi/snappr-bookings-api-openapi.yml
- filename: snappr-coverage-api-openapi.yml
  format: yaml
  label: Snappr Coverage API
  slug: snappr-coverage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/snappr/openapi/snappr-coverage-api-openapi.yml
- filename: snappr-editing-job-types-api-openapi.yml
  format: yaml
  label: Snappr Editing Job Types API
  slug: snappr-editing-job-types-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/snappr/openapi/snappr-editing-job-types-api-openapi.yml
- filename: snappr-editing-jobs-api-openapi.yml
  format: yaml
  label: Snappr Editing Jobs API
  slug: snappr-editing-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/snappr/openapi/snappr-editing-jobs-api-openapi.yml
- filename: snappr-images-api-openapi.yml
  format: yaml
  label: Snappr Images API
  slug: snappr-images-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/snappr/openapi/snappr-images-api-openapi.yml
- filename: snappr-presets-api-openapi.yml
  format: yaml
  label: Snappr Presets API
  slug: snappr-presets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/snappr/openapi/snappr-presets-api-openapi.yml
- filename: snappr-shoot-types-api-openapi.yml
  format: yaml
  label: Snappr Shoot Types API
  slug: snappr-shoot-types-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/snappr/openapi/snappr-shoot-types-api-openapi.yml
- filename: snappr-videos-api-openapi.yml
  format: yaml
  label: Snappr Videos API
  slug: snappr-videos-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/snappr/openapi/snappr-videos-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: snappr.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
hosts:
- cert_expires: Jul  3 12:27:33 2027 GMT
  host: snappr.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 18 05:56:48 2027 GMT
  host: docs.snappr.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jul  3 12:27:33 2027 GMT
  host: api.snappr.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Snappr Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Snappr, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Snappr
provider_slug: snappr
slug: snappr-domain-security
source_filename: snappr-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: snappr.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jul  3 12:27:33 2027 GMT\n  hsts: false\n- host: docs.snappr.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 18 05:56:48 2027 GMT\n  hsts: false\n- host: api.snappr.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jul  3 12:27:33 2027 GMT\n  hsts: null\ndomains:\n- domain: snappr.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/snappr/security/snappr-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Marketplace
- Photography
- Videography
- Visual Content
- Photo Editing
- On-Demand
- Enterprise
---
