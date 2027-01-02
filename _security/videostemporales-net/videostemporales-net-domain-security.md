---
api_specs:
- filename: videostemporales-net-capabilities-api-openapi.yml
  format: yaml
  label: Videos Temporales Capabilities API
  slug: videostemporales-net-capabilities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/videostemporales-net/openapi/videostemporales-net-capabilities-api-openapi.yml
- filename: videostemporales-net-upload-api-openapi.yml
  format: yaml
  label: Videos Temporales Upload API
  slug: videostemporales-net-upload-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/videostemporales-net/openapi/videostemporales-net-upload-api-openapi.yml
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
  domain: videostemporales.net
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  9 15:35:02 2027 GMT
  host: videostemporales.net
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 17 20:54:10 2027 GMT
  host: api.videostemporales.net
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Videos Temporales Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Videos Temporales, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Videos Temporales
provider_slug: videostemporales-net
slug: videostemporales-net-domain-security
source_filename: videostemporales-net-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: videostemporales.net\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  9 15:35:02 2027 GMT\n  hsts: false\n- host: api.videostemporales.net\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 17 20:54:10 2027 GMT\n  hsts: null\ndomains:\n- domain: videostemporales.net\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/videostemporales-net/security/videostemporales-net-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
---
