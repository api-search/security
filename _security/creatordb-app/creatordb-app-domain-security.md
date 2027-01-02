---
api_specs:
- filename: creatordb-app-ai-search-api-openapi.yml
  format: yaml
  label: creatordb-app AI Search API
  slug: creatordb-app-ai-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/creatordb-app/openapi/creatordb-app-ai-search-api-openapi.yml
- filename: creatordb-app-general-operations-api-openapi.yml
  format: yaml
  label: creatordb-app General Operations API
  slug: creatordb-app-general-operations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/creatordb-app/openapi/creatordb-app-general-operations-api-openapi.yml
- filename: creatordb-app-instagram-api-openapi.yml
  format: yaml
  label: creatordb-app Instagram API
  slug: creatordb-app-instagram-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/creatordb-app/openapi/creatordb-app-instagram-api-openapi.yml
- filename: creatordb-app-sponsor-api-openapi.yml
  format: yaml
  label: creatordb-app Sponsor API
  slug: creatordb-app-sponsor-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/creatordb-app/openapi/creatordb-app-sponsor-api-openapi.yml
- filename: creatordb-app-tiktok-api-openapi.yml
  format: yaml
  label: creatordb-app Tik Tok API
  slug: creatordb-app-tiktok-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/creatordb-app/openapi/creatordb-app-tiktok-api-openapi.yml
- filename: creatordb-app-youtube-api-openapi.yml
  format: yaml
  label: creatordb-app YouTube API
  slug: creatordb-app-youtube-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/creatordb-app/openapi/creatordb-app-youtube-api-openapi.yml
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
  domain: creatordb.app
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 27 21:45:28 2027 GMT
  host: creatordb.app
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 25 23:34:52 2027 GMT
  host: docs.creatordb.app
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 12 20:57:41 2027 GMT
  host: apiv3.creatordb.app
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
name: creatordb-app Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for creatordb-app, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: creatordb-app
provider_slug: creatordb-app
slug: creatordb-app-domain-security
source_filename: creatordb-app-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: creatordb.app\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 27 21:45:28 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.creatordb.app\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 25 23:34:52 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: apiv3.creatordb.app\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 12 20:57:41 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: creatordb.app\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published:\
  \ false\n"
source_yaml_url: https://artifacts.apis.io/creatordb-app/security/creatordb-app-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Creator Data
- Influencer Marketing
- Analytics
- Asia
---
