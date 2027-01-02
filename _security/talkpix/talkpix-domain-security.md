---
api_specs:
- filename: talkpix-estimate-api-openapi.yml
  format: yaml
  label: TalkPix API Estimate API
  slug: talkpix-estimate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/talkpix/openapi/talkpix-estimate-api-openapi.yml
- filename: talkpix-me-api-openapi.yml
  format: yaml
  label: TalkPix API Me API
  slug: talkpix-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/talkpix/openapi/talkpix-me-api-openapi.yml
- filename: talkpix-talkpix-api-api-api-openapi.yml
  format: yaml
  label: TalkPix API TalkPix API API
  slug: talkpix-talkpix-api-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/talkpix/openapi/talkpix-talkpix-api-api-api-openapi.yml
- filename: talkpix-uploads-api-openapi.yml
  format: yaml
  label: TalkPix API Uploads API
  slug: talkpix-uploads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/talkpix/openapi/talkpix-uploads-api-openapi.yml
- filename: talkpix-videos-api-openapi.yml
  format: yaml
  label: TalkPix API Videos API
  slug: talkpix-videos-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/talkpix/openapi/talkpix-videos-api-openapi.yml
- filename: talkpix-voices-api-openapi.yml
  format: yaml
  label: TalkPix API Voices API
  slug: talkpix-voices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/talkpix/openapi/talkpix-voices-api-openapi.yml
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
  domain: talkpix.ai
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 19 19:14:00 2027 GMT
  host: www.talkpix.ai
  hsts: true
  hsts_max_age: 63072000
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
name: TalkPix API Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for TalkPix API, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: TalkPix API
provider_slug: talkpix
slug: talkpix-domain-security
source_filename: talkpix-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.talkpix.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 19 19:14:00 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: talkpix.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/talkpix/security/talkpix-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Artificial Intelligence
- Video
- Talking Photo
- Media
---
