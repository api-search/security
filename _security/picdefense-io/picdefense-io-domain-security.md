---
api_specs:
- filename: picdefense-io-backlinks-api-openapi.yml
  format: yaml
  label: PicDefense Backlinks API
  slug: picdefense-io-backlinks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/picdefense-io/openapi/picdefense-io-backlinks-api-openapi.yml
- filename: picdefense-io-checkimagerisk-api-openapi.yml
  format: yaml
  label: PicDefense Check Image Risk API
  slug: picdefense-io-checkimagerisk-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/picdefense-io/openapi/picdefense-io-checkimagerisk-api-openapi.yml
- filename: picdefense-io-credits-api-openapi.yml
  format: yaml
  label: PicDefense Credits API
  slug: picdefense-io-credits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/picdefense-io/openapi/picdefense-io-credits-api-openapi.yml
- filename: picdefense-io-exif-api-openapi.yml
  format: yaml
  label: PicDefense Exif API
  slug: picdefense-io-exif-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/picdefense-io/openapi/picdefense-io-exif-api-openapi.yml
- filename: picdefense-io-face-api-openapi.yml
  format: yaml
  label: PicDefense Face API
  slug: picdefense-io-face-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/picdefense-io/openapi/picdefense-io-face-api-openapi.yml
- filename: picdefense-io-labels-api-openapi.yml
  format: yaml
  label: PicDefense Labels API
  slug: picdefense-io-labels-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/picdefense-io/openapi/picdefense-io-labels-api-openapi.yml
- filename: picdefense-io-landmark-api-openapi.yml
  format: yaml
  label: PicDefense Landmark API
  slug: picdefense-io-landmark-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/picdefense-io/openapi/picdefense-io-landmark-api-openapi.yml
- filename: picdefense-io-logo-api-openapi.yml
  format: yaml
  label: PicDefense Logo API
  slug: picdefense-io-logo-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/picdefense-io/openapi/picdefense-io-logo-api-openapi.yml
- filename: picdefense-io-safesearch-api-openapi.yml
  format: yaml
  label: PicDefense Safesearch API
  slug: picdefense-io-safesearch-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/picdefense-io/openapi/picdefense-io-safesearch-api-openapi.yml
- filename: picdefense-io-text-api-openapi.yml
  format: yaml
  label: PicDefense Text API
  slug: picdefense-io-text-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/picdefense-io/openapi/picdefense-io-text-api-openapi.yml
- filename: picdefense-io-watermark-api-openapi.yml
  format: yaml
  label: PicDefense Watermark API
  slug: picdefense-io-watermark-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/picdefense-io/openapi/picdefense-io-watermark-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: picdefense.io
  mta_sts: true
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: true
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 20 12:22:05 2027 GMT
  host: picdefense.io
  hsts: false
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Jan 20 12:22:05 2027 GMT
  host: app.picdefense.io
  hsts: false
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: PicDefense Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for PicDefense, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: PicDefense
provider_slug: picdefense-io
slug: picdefense-io-domain-security
source_filename: picdefense-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: picdefense.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 20 12:22:05 2027 GMT\n  hsts: false\n- host: app.picdefense.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 20 12:22:05 2027 GMT\n  hsts: false\ndomains:\n- domain: picdefense.io\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/picdefense-io/security/picdefense-io-domain-security.yml
summary_line: TLSv1.3 · DNSSEC · DMARC
tags:
- Image Compliance
- Artificial Intelligence
- Software-as-a-Service
- Legal Tech
- Website Security
- Company
---
