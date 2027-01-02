---
api_specs:
- filename: beatoven-tasks-api-openapi.yml
  format: yaml
  label: Beatoven.ai Tasks API
  slug: beatoven-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/beatoven/openapi/beatoven-tasks-api-openapi.yml
- filename: beatoven-tracks-api-openapi.yml
  format: yaml
  label: Beatoven.ai Tracks API
  slug: beatoven-tracks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/beatoven/openapi/beatoven-tracks-api-openapi.yml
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
  domain: beatoven.ai
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Jan 24 04:12:48 2027 GMT
  host: www.beatoven.ai
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- host: public-api.beatoven.ai
  https: false
  https_record:
    present: false
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Beatoven.ai Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Beatoven.ai, probed live across 2 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Beatoven.ai
provider_slug: beatoven
slug: beatoven-domain-security
source_filename: beatoven-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.beatoven.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 24 04:12:48 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: public-api.beatoven.ai\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: beatoven.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/beatoven/security/beatoven-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Artificial Intelligence
- Music
- Music Generation
- Generative Audio
- Text-to-Music
- Text To SFX
- Royalty-Free Music
- Background Music
- Video Creators
- Podcasts
- Stems
- Fairly Trained
- India
---
