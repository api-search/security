---
api_specs:
- filename: tryslicemedia-com-account-api-openapi.yml
  format: yaml
  label: Slice Account API
  slug: tryslicemedia-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tryslicemedia-com/openapi/tryslicemedia-com-account-api-openapi.yml
- filename: tryslicemedia-com-clips-api-openapi.yml
  format: yaml
  label: Slice Clips API
  slug: tryslicemedia-com-clips-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tryslicemedia-com/openapi/tryslicemedia-com-clips-api-openapi.yml
- filename: tryslicemedia-com-episodes-api-openapi.yml
  format: yaml
  label: Slice Episodes API
  slug: tryslicemedia-com-episodes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tryslicemedia-com/openapi/tryslicemedia-com-episodes-api-openapi.yml
- filename: tryslicemedia-com-jobs-api-openapi.yml
  format: yaml
  label: Slice Jobs API
  slug: tryslicemedia-com-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tryslicemedia-com/openapi/tryslicemedia-com-jobs-api-openapi.yml
- filename: tryslicemedia-com-tools-api-openapi.yml
  format: yaml
  label: Slice Tools API
  slug: tryslicemedia-com-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tryslicemedia-com/openapi/tryslicemedia-com-tools-api-openapi.yml
- filename: tryslicemedia-com-transcripts-api-openapi.yml
  format: yaml
  label: Slice Transcripts API
  slug: tryslicemedia-com-transcripts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tryslicemedia-com/openapi/tryslicemedia-com-transcripts-api-openapi.yml
- filename: tryslicemedia-com-webhooks-api-openapi.yml
  format: yaml
  label: Slice Webhooks API
  slug: tryslicemedia-com-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tryslicemedia-com/openapi/tryslicemedia-com-webhooks-api-openapi.yml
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
  domain: tryslicemedia.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 27 13:39:08 2027 GMT
  host: tryslicemedia.com
  hsts: true
  hsts_max_age: 31536000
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
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Slice Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Slice, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Slice
provider_slug: tryslicemedia-com
slug: tryslicemedia-com-domain-security
source_filename: tryslicemedia-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: tryslicemedia.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 27 13:39:08 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: tryslicemedia.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/tryslicemedia-com/security/tryslicemedia-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Podcasts
- Media Tools
- Content Creation
- Software-as-a-Service
---
