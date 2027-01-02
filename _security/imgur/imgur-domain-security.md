---
api_specs:
- filename: imgur-account-api-openapi.yml
  format: yaml
  label: Imgur Account API
  slug: imgur-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/imgur/openapi/imgur-account-api-openapi.yml
- filename: imgur-album-api-openapi.yml
  format: yaml
  label: Imgur Album API
  slug: imgur-album-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/imgur/openapi/imgur-album-api-openapi.yml
- filename: imgur-auth-api-openapi.yml
  format: yaml
  label: Imgur Auth API
  slug: imgur-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/imgur/openapi/imgur-auth-api-openapi.yml
- filename: imgur-comment-api-openapi.yml
  format: yaml
  label: Imgur Comment API
  slug: imgur-comment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/imgur/openapi/imgur-comment-api-openapi.yml
- filename: imgur-gallery-api-openapi.yml
  format: yaml
  label: Imgur Gallery API
  slug: imgur-gallery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/imgur/openapi/imgur-gallery-api-openapi.yml
- filename: imgur-image-api-openapi.yml
  format: yaml
  label: Imgur Image API
  slug: imgur-image-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/imgur/openapi/imgur-image-api-openapi.yml
- filename: imgur-memegen-api-openapi.yml
  format: yaml
  label: Imgur Memegen API
  slug: imgur-memegen-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/imgur/openapi/imgur-memegen-api-openapi.yml
- filename: imgur-notification-api-openapi.yml
  format: yaml
  label: Imgur Notification API
  slug: imgur-notification-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/imgur/openapi/imgur-notification-api-openapi.yml
- filename: imgur-tags-api-openapi.yml
  format: yaml
  label: Imgur Tags API
  slug: imgur-tags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/imgur/openapi/imgur-tags-api-openapi.yml
- filename: imgur-topic-api-openapi.yml
  format: yaml
  label: Imgur Topic API
  slug: imgur-topic-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/imgur/openapi/imgur-topic-api-openapi.yml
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
  domain: imgur.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - atlassian
  - google
  - microsoft
  - postman
hosts:
- cert_expires: Feb 15 23:59:59 2027 GMT
  host: imgur.com
  hsts: true
  hsts_max_age: 300
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
- cert_expires: Feb 15 23:59:59 2027 GMT
  host: api.imgur.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
- cert_expires: Feb 10 15:08:12 2027 GMT
  host: apidocs.imgur.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Imgur Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Imgur, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.2); 3 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Imgur
provider_slug: imgur
slug: imgur-domain-security
source_filename: imgur-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: imgur.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Feb 15 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 300\n- host: api.imgur.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Feb 15 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: apidocs.imgur.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 10 15:08:12 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: imgur.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - atlassian\n  - google\n  - microsoft\n  - postman\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked:\
  \ '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/imgur/security/imgur-domain-security.yml
summary_line: TLSv1.2 · HSTS · DMARC
tags:
- Photography
- Image
- Image Hosting
- Albums
- Gallery
- Social
- Memes
- Content Sharing
- Public APIs
---
