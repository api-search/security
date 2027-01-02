---
api_specs:
- filename: vimeo-asyncapi.yml
  format: yaml
  label: Vimeo Webhooks
  slug: webhooks
  spec_type: AsyncAPI
  url: https://raw.githubusercontent.com/api-evangelist/vimeo/refs/heads/main/openapi/vimeo-asyncapi.yml
- filename: vimeo-albums-api-openapi.yml
  format: yaml
  label: Vimeo Albums API
  slug: vimeo-albums-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vimeo/openapi/vimeo-albums-api-openapi.yml
- filename: vimeo-channels-api-openapi.yml
  format: yaml
  label: Vimeo Channels API
  slug: vimeo-channels-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vimeo/openapi/vimeo-channels-api-openapi.yml
- filename: vimeo-users-api-openapi.yml
  format: yaml
  label: Vimeo Users API
  slug: vimeo-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vimeo/openapi/vimeo-users-api-openapi.yml
- filename: vimeo-videos-api-openapi.yml
  format: yaml
  label: Vimeo Videos API
  slug: vimeo-videos-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vimeo/openapi/vimeo-videos-api-openapi.yml
description: ''
domains:
- bimi: true
  caa:
  - 0 issue "amazon.com"
  - 0 issue "digicert.com"
  - 0 issue "globalsign.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  - 0 issuewild "digicert.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: vimeo.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - adobe
  - amazon-ses
  - anthropic
  - apple
  - atlassian
  - dropbox
  - facebook
  - google
  - hubspot
  - microsoft
  - notion
  - openai
  - stripe
hosts:
- cert_expires: Jan 30 14:03:19 2027 GMT
  host: vimeo.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  4 23:42:01 2027 GMT
  host: help.vimeo.com
  hsts: true
  hsts_max_age: 259200
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 30 14:03:19 2027 GMT
  host: api.vimeo.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Vimeo Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Vimeo, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Vimeo
provider_slug: vimeo
slug: vimeo-domain-security
source_filename: vimeo-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: vimeo.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 30 14:03:19 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: help.vimeo.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  4 23:42:01 2027 GMT\n  hsts: true\n  hsts_max_age: 259200\n- host: api.vimeo.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 30 14:03:19 2027 GMT\n  hsts: null\ndomains:\n- domain: vimeo.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"amazon.com\"\n  - 0 issue \"digicert.com\"\n  - 0 issue \"globalsign.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issuewild \"digicert.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - adobe\n  - amazon-ses\n\
  \  - anthropic\n  - apple\n  - atlassian\n  - dropbox\n  - facebook\n  - google\n  - hubspot\n  - microsoft\n  - notion\n  - openai\n  - stripe\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/vimeo/security/vimeo-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Video
- Streaming
- Video Hosting
- Live Streaming
- Media
- OTT
---
