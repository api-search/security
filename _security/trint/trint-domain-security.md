---
api_specs:
- filename: trint-export-api-openapi.yml
  format: yaml
  label: Trint Export API
  slug: trint-export-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trint/openapi/trint-export-api-openapi.yml
- filename: trint-realtime-api-openapi.yml
  format: yaml
  label: Trint Realtime API
  slug: trint-realtime-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trint/openapi/trint-realtime-api-openapi.yml
- filename: trint-transcripts-and-files-api-openapi.yml
  format: yaml
  label: Trint Transcripts and Files API
  slug: trint-transcripts-and-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trint/openapi/trint-transcripts-and-files-api-openapi.yml
- filename: trint-translations-api-openapi.yml
  format: yaml
  label: Trint Translations API
  slug: trint-translations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trint/openapi/trint-translations-api-openapi.yml
- filename: trint-upload-and-transcribe-api-openapi.yml
  format: yaml
  label: Trint Upload and Transcribe API
  slug: trint-upload-and-transcribe-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trint/openapi/trint-upload-and-transcribe-api-openapi.yml
- filename: trint-webhooks-api-openapi.yml
  format: yaml
  label: Trint Webhooks API
  slug: trint-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trint/openapi/trint-webhooks-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "digicert.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  - 0 issuewild "amazon.com"
  - 0 issuewild "amazonaws.com"
  - 0 issuewild "amazontrust.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: trint.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - google
hosts:
- cert_expires: Jun 16 17:16:51 2027 GMT
  host: trint.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 13 23:59:59 2027 GMT
  host: dev.trint.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jun 16 17:16:51 2027 GMT
  host: upload.trint.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Trint Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Trint, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Trint
provider_slug: trint
slug: trint-domain-security
source_filename: trint-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: trint.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 16 17:16:51 2027 GMT\n  hsts: false\n- host: dev.trint.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 13 23:59:59 2027 GMT\n  hsts: false\n- host: upload.trint.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 16 17:16:51 2027 GMT\n  hsts: null\ndomains:\n- domain: trint.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"digicert.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issuewild \"amazon.com\"\n  - 0 issuewild \"amazonaws.com\"\n  - 0 issuewild \"amazontrust.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts:\
  \ false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/trint/security/trint-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Audio Transcription
- Transcription
- Speech-to-Text
- Media
- Journalism
- Artificial Intelligence
- Captions
---
