---
api_specs:
- filename: happyscribe-exports-api-openapi.yml
  format: yaml
  label: Happy Scribe Exports API
  slug: happyscribe-exports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/happyscribe/openapi/happyscribe-exports-api-openapi.yml
- filename: happyscribe-glossaries-and-style-guides-api-openapi.yml
  format: yaml
  label: Happy Scribe Glossaries and Style Guides API
  slug: happyscribe-glossaries-and-style-guides-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/happyscribe/openapi/happyscribe-glossaries-and-style-guides-api-openapi.yml
- filename: happyscribe-orders-api-openapi.yml
  format: yaml
  label: Happy Scribe Orders API
  slug: happyscribe-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/happyscribe/openapi/happyscribe-orders-api-openapi.yml
- filename: happyscribe-organization-memberships-api-openapi.yml
  format: yaml
  label: Happy Scribe Organization Memberships API
  slug: happyscribe-organization-memberships-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/happyscribe/openapi/happyscribe-organization-memberships-api-openapi.yml
- filename: happyscribe-organizations-api-openapi.yml
  format: yaml
  label: Happy Scribe Organizations API
  slug: happyscribe-organizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/happyscribe/openapi/happyscribe-organizations-api-openapi.yml
- filename: happyscribe-transcriptions-api-openapi.yml
  format: yaml
  label: Happy Scribe Transcriptions API
  slug: happyscribe-transcriptions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/happyscribe/openapi/happyscribe-transcriptions-api-openapi.yml
- filename: happyscribe-uploads-api-openapi.yml
  format: yaml
  label: Happy Scribe Uploads API
  slug: happyscribe-uploads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/happyscribe/openapi/happyscribe-uploads-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issuewild "digicert.com; cansignhttpexchanges=yes"
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "pki.goog; cansignhttpexchanges=yes"
  - 0 issuewild "ssl.com"
  - 0 issue "amazontrust.com"
  - 0 issue "comodoca.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: happyscribe.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - google
  - microsoft
  - stripe
hosts:
- cert_expires: Feb 14 20:07:02 2027 GMT
  host: www.happyscribe.com
  hsts: true
  hsts_max_age: 15552000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Jan 25 06:47:18 2027 GMT
  host: dev.happyscribe.com
  hsts: true
  hsts_max_age: 31556952
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Happy Scribe Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Happy Scribe, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Happy Scribe
provider_slug: happyscribe
slug: happyscribe-domain-security
source_filename: happyscribe-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.happyscribe.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 14 20:07:02 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\n- host: dev.happyscribe.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 25 06:47:18 2027 GMT\n  hsts: true\n  hsts_max_age: 31556952\ndomains:\n- domain: happyscribe.com\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issuewild \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issuewild \"ssl.com\"\n  - 0 issue \"amazontrust.com\"\n  - 0 issue \"comodoca.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - google\n  - microsoft\n\
  \  - stripe\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/happyscribe/security/happyscribe-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Audio Transcription
- Transcription
- Speech-to-Text
- Subtitles
- Captions
- Translation
---
