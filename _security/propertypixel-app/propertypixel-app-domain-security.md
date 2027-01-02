---
api_specs:
- filename: propertypixel-app-account-api-openapi.yml
  format: yaml
  label: PropertyPixel Account API
  slug: propertypixel-app-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/propertypixel-app/openapi/propertypixel-app-account-api-openapi.yml
- filename: propertypixel-app-downloads-api-openapi.yml
  format: yaml
  label: PropertyPixel Downloads API
  slug: propertypixel-app-downloads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/propertypixel-app/openapi/propertypixel-app-downloads-api-openapi.yml
- filename: propertypixel-app-edit-options-api-openapi.yml
  format: yaml
  label: PropertyPixel Edit options API
  slug: propertypixel-app-edit-options-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/propertypixel-app/openapi/propertypixel-app-edit-options-api-openapi.yml
- filename: propertypixel-app-editing-api-openapi.yml
  format: yaml
  label: PropertyPixel Editing API
  slug: propertypixel-app-editing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/propertypixel-app/openapi/propertypixel-app-editing-api-openapi.yml
- filename: propertypixel-app-jobs-api-openapi.yml
  format: yaml
  label: PropertyPixel Jobs API
  slug: propertypixel-app-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/propertypixel-app/openapi/propertypixel-app-jobs-api-openapi.yml
- filename: propertypixel-app-listing-videos-api-openapi.yml
  format: yaml
  label: PropertyPixel Listing videos API
  slug: propertypixel-app-listing-videos-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/propertypixel-app/openapi/propertypixel-app-listing-videos-api-openapi.yml
- filename: propertypixel-app-photos-api-openapi.yml
  format: yaml
  label: PropertyPixel Photos API
  slug: propertypixel-app-photos-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/propertypixel-app/openapi/propertypixel-app-photos-api-openapi.yml
- filename: propertypixel-app-projects-api-openapi.yml
  format: yaml
  label: PropertyPixel Projects API
  slug: propertypixel-app-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/propertypixel-app/openapi/propertypixel-app-projects-api-openapi.yml
- filename: propertypixel-app-quotes-api-openapi.yml
  format: yaml
  label: PropertyPixel Quotes API
  slug: propertypixel-app-quotes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/propertypixel-app/openapi/propertypixel-app-quotes-api-openapi.yml
- filename: propertypixel-app-recommendations-api-openapi.yml
  format: yaml
  label: PropertyPixel Recommendations API
  slug: propertypixel-app-recommendations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/propertypixel-app/openapi/propertypixel-app-recommendations-api-openapi.yml
- filename: propertypixel-app-uploads-api-openapi.yml
  format: yaml
  label: PropertyPixel Uploads API
  slug: propertypixel-app-uploads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/propertypixel-app/openapi/propertypixel-app-uploads-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "sectigo.com"
  - 0 issue "amazon.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: propertypixel.app
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - stripe
hosts:
- cert_expires: Feb 13 10:46:42 2027 GMT
  host: propertypixel.app
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 13 10:46:42 2027 GMT
  host: docs.propertypixel.app
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 13 10:46:42 2027 GMT
  host: api.propertypixel.app
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: PropertyPixel Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for PropertyPixel, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: PropertyPixel
provider_slug: propertypixel-app
slug: propertypixel-app-domain-security
source_filename: propertypixel-app-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: propertypixel.app\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 13 10:46:42 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.propertypixel.app\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 13 10:46:42 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.propertypixel.app\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 13 10:46:42 2027 GMT\n  hsts: null\ndomains:\n- domain: propertypixel.app\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"sectigo.com\"\n  - 0 issue \"amazon.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - stripe\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt:\
  \ false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/propertypixel-app/security/propertypixel-app-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Real Estate
- Artificial Intelligence
- Photo Editing
- Virtual Staging
- Marketing
---
