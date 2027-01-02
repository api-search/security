---
api_specs:
- filename: vidwords-com-channels-api-openapi.yml
  format: yaml
  label: VidWords Channels API
  slug: vidwords-com-channels-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vidwords-com/openapi/vidwords-com-channels-api-openapi.yml
- filename: vidwords-com-transcripts-api-openapi.yml
  format: yaml
  label: VidWords Transcripts API
  slug: vidwords-com-transcripts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vidwords-com/openapi/vidwords-com-transcripts-api-openapi.yml
- filename: vidwords-com-webhooks-api-openapi.yml
  format: yaml
  label: VidWords Webhooks API
  slug: vidwords-com-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vidwords-com/openapi/vidwords-com-webhooks-api-openapi.yml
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
  domain: vidwords.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  9 17:13:24 2027 GMT
  host: vidwords.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: VidWords Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for VidWords, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: VidWords
provider_slug: vidwords-com
slug: vidwords-com-domain-security
source_filename: vidwords-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: vidwords.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  9 17:13:24 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: vidwords.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/vidwords-com/security/vidwords-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Video
- Transcripts
- Artificial Intelligence
- Chrome Extension
---
