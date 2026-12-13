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
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-28'
    published: false
  dnssec: false
  domain: vidwords.com
  spf: true
hosts:
- cert_expires: Jan  8 04:42:42 2027 GMT
  host: vidwords.com
  hsts: true
  hsts_max_age: 31536000
  https: true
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
source_yaml: "generated: '2026-11-28'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: vidwords.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan  8 04:42:42 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: vidwords.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-28'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/vidwords-com/security/vidwords-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Video
- Transcripts
- Artificial Intelligence
- Chrome Extension
---
