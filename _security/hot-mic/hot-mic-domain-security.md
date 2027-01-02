---
api_specs:
- filename: hot-mic-presence-api-openapi.yml
  format: yaml
  label: Hot Mic Presence API
  slug: hot-mic-presence-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hot-mic/openapi/hot-mic-presence-api-openapi.yml
- filename: hot-mic-streams-api-openapi.yml
  format: yaml
  label: Hot Mic Streams API
  slug: hot-mic-streams-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hot-mic/openapi/hot-mic-streams-api-openapi.yml
- filename: hot-mic-studio-api-openapi.yml
  format: yaml
  label: Hot Mic Studio API
  slug: hot-mic-studio-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hot-mic/openapi/hot-mic-studio-api-openapi.yml
- filename: hot-mic-users-api-openapi.yml
  format: yaml
  label: Hot Mic Users API
  slug: hot-mic-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hot-mic/openapi/hot-mic-users-api-openapi.yml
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
  domain: hotmic.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Mar  1 14:55:36 2027 GMT
  host: hotmic.io
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  1 23:59:59 2027 GMT
  host: public-api.hotmic.io
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Hot Mic Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Hot Mic, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Hot Mic
provider_slug: hot-mic
slug: hot-mic-domain-security
source_filename: hot-mic-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: hotmic.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  1 14:55:36 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: public-api.hotmic.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  1 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: hotmic.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/hot-mic/security/hot-mic-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Video
- Live Streaming
- Creator Content
- SDK
---
