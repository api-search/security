---
api_specs:
- filename: magicslides-app-presentations-api-openapi.yml
  format: yaml
  label: MagicSlides Presentations API
  slug: magicslides-app-presentations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/magicslides-app/openapi/magicslides-app-presentations-api-openapi.yml
- filename: magicslides-app-studio-api-openapi.yml
  format: yaml
  label: MagicSlides Studio API
  slug: magicslides-app-studio-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/magicslides-app/openapi/magicslides-app-studio-api-openapi.yml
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
  domain: magicslides.app
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ?all
  tls_rpt: false
  txt_verifications:
  - google
  - openai
hosts:
- cert_expires: Feb 19 00:07:49 2027 GMT
  host: magicslides.app
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 21 16:37:44 2027 GMT
  host: www.magicslides.app
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  8 13:21:47 2027 GMT
  host: api.magicslides.app
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: MagicSlides Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for MagicSlides, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: MagicSlides
provider_slug: magicslides-app
slug: magicslides-app-domain-security
source_filename: magicslides-app-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: magicslides.app\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 19 00:07:49 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: www.magicslides.app\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 21 16:37:44 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.magicslides.app\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  8 13:21:47 2027 GMT\n  hsts: false\ndomains:\n- domain: magicslides.app\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ?all\n  txt_verifications:\n  - google\n  - openai\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/magicslides-app/security/magicslides-app-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Artificial Intelligence
- Presentation
- Automation
- Software-as-a-Service
- Productivity
---
