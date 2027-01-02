---
api_specs:
- filename: transcriptapi-io-auth-api-openapi.yml
  format: yaml
  label: transcriptapi-io Auth API
  slug: transcriptapi-io-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/transcriptapi-io/openapi/transcriptapi-io-auth-api-openapi.yml
- filename: transcriptapi-io-channels-api-openapi.yml
  format: yaml
  label: transcriptapi-io Channels API
  slug: transcriptapi-io-channels-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/transcriptapi-io/openapi/transcriptapi-io-channels-api-openapi.yml
- filename: transcriptapi-io-health-api-openapi.yml
  format: yaml
  label: transcriptapi-io Health API
  slug: transcriptapi-io-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/transcriptapi-io/openapi/transcriptapi-io-health-api-openapi.yml
- filename: transcriptapi-io-playlists-api-openapi.yml
  format: yaml
  label: transcriptapi-io Playlists API
  slug: transcriptapi-io-playlists-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/transcriptapi-io/openapi/transcriptapi-io-playlists-api-openapi.yml
- filename: transcriptapi-io-public-tools-api-openapi.yml
  format: yaml
  label: transcriptapi-io Public tools API
  slug: transcriptapi-io-public-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/transcriptapi-io/openapi/transcriptapi-io-public-tools-api-openapi.yml
- filename: transcriptapi-io-search-api-openapi.yml
  format: yaml
  label: transcriptapi-io Search API
  slug: transcriptapi-io-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/transcriptapi-io/openapi/transcriptapi-io-search-api-openapi.yml
- filename: transcriptapi-io-transcripts-api-openapi.yml
  format: yaml
  label: transcriptapi-io Transcripts API
  slug: transcriptapi-io-transcripts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/transcriptapi-io/openapi/transcriptapi-io-transcripts-api-openapi.yml
- filename: transcriptapi-io-webhooks-api-openapi.yml
  format: yaml
  label: transcriptapi-io Webhooks API
  slug: transcriptapi-io-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/transcriptapi-io/openapi/transcriptapi-io-webhooks-api-openapi.yml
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
  domain: transcriptapi.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: transcript1.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  6 06:18:53 2027 GMT
  host: transcriptapi.io
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  5 00:45:40 2027 GMT
  host: api.transcriptapi.io
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 10 17:57:20 2027 GMT
  host: api.transcript1.com
  hsts: null
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: transcriptapi-io Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for transcriptapi-io, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: transcriptapi-io
provider_slug: transcriptapi-io
slug: transcriptapi-io-domain-security
source_filename: transcriptapi-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: transcriptapi.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  6 06:18:53 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.transcriptapi.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  5 00:45:40 2027 GMT\n  hsts: null\n- host: api.transcript1.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 10 17:57:20 2027 GMT\n  hsts: null\ndomains:\n- domain: transcriptapi.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n  \
  \  published: false\n- domain: transcript1.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/transcriptapi-io/security/transcriptapi-io-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Company
- YouTube
- Transcripts
- Data
---
