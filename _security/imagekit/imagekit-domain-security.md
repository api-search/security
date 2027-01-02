---
api_specs:
- filename: imagekit-account-management-api-api-openapi.yml
  format: yaml
  label: ImageKit Account Management API
  slug: imagekit-account-management-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/imagekit/openapi/imagekit-account-management-api-api-openapi.yml
- filename: imagekit-caching-api-openapi.yml
  format: yaml
  label: ImageKit Caching API
  slug: imagekit-caching-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/imagekit/openapi/imagekit-caching-api-openapi.yml
- filename: imagekit-digital-asset-management-dam-api-openapi.yml
  format: yaml
  label: ImageKit Digital Asset Management (DAM) API
  slug: imagekit-digital-asset-management-dam-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/imagekit/openapi/imagekit-digital-asset-management-dam-api-openapi.yml
- filename: imagekit-dummy-test-api-openapi.yml
  format: yaml
  label: ImageKit Dummy Test API
  slug: imagekit-dummy-test-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/imagekit/openapi/imagekit-dummy-test-api-openapi.yml
- filename: imagekit-file-metadata-api-openapi.yml
  format: yaml
  label: ImageKit File Metadata API
  slug: imagekit-file-metadata-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/imagekit/openapi/imagekit-file-metadata-api-openapi.yml
- filename: imagekit-upload-file-api-openapi.yml
  format: yaml
  label: ImageKit Upload File API
  slug: imagekit-upload-file-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/imagekit/openapi/imagekit-upload-file-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issuewild "amazon.com"
  - 0 issuewild "sectigo.com"
  - 0 issue "amazon.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  - 0 issue "sectigo.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: imagekit.io
  mta_sts: true
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: true
  txt_verifications:
  - apple
  - facebook
  - google
hosts:
- cert_expires: May  7 23:59:59 2027 GMT
  host: imagekit.io
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  4 23:59:59 2027 GMT
  host: api.imagekit.io
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: ImageKit Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for ImageKit, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: ImageKit
provider_slug: imagekit
slug: imagekit-domain-security
source_filename: imagekit-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: imagekit.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May  7 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.imagekit.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  4 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: imagekit.io\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issuewild \"amazon.com\"\n  - 0 issuewild \"sectigo.com\"\n  - 0 issue \"amazon.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  - 0 issue \"sectigo.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - apple\n  - facebook\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/imagekit/security/imagekit-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Image
- Video
- CDN
- Media
- Optimization
- Transformation
- Digital Asset Management
- Storage
- Cache
- Upload
---
