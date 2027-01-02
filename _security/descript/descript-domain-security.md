---
api_specs:
- filename: descript-api-endpoints-api-openapi.yml
  format: yaml
  label: Descript API Endpoints API
  slug: descript-api-endpoints-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/descript/openapi/descript-api-endpoints-api-openapi.yml
- filename: descript-edit-in-descript-api-openapi.yml
  format: yaml
  label: Descript Edit in Descript API
  slug: descript-edit-in-descript-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/descript/openapi/descript-edit-in-descript-api-openapi.yml
- filename: descript-export-from-descript-api-openapi.yml
  format: yaml
  label: Descript Export from Descript API
  slug: descript-export-from-descript-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/descript/openapi/descript-export-from-descript-api-openapi.yml
description: ''
domains:
- bimi: true
  caa:
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  - 0 issue "amazon.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: descript.com
  mta_sts: true
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: true
  txt_verifications:
  - ahrefs
  - anthropic
  - apple
  - facebook
  - google
  - microsoft
  - notion
  - openai
  - stripe
  - zoom
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: descriptapi.com
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 23 11:36:14 2027 GMT
  host: www.descript.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 27 15:07:34 2027 GMT
  host: docs.descriptapi.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  2 15:43:34 2027 GMT
  host: descriptapi.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Descript Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Descript, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Descript
provider_slug: descript
slug: descript-domain-security
source_filename: descript-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.descript.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 23 11:36:14 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.descriptapi.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 27 15:07:34 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: descriptapi.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  2 15:43:34 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: descript.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  - 0 issue \"amazon.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - ahrefs\n  - anthropic\n  - apple\n  - facebook\n  - google\n  - microsoft\n  - notion\n  - openai\n\
  \  - stripe\n  - zoom\n  mx: 5\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: descriptapi.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/descript/security/descript-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Artificial Intelligence
- Audio Editing
- Captions
- Media
- Podcasts
- Transcription
- Video Editing
- Audio
---
