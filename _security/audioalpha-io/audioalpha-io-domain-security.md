---
api_specs:
- filename: audioalpha-io-episode-api-openapi.yml
  format: yaml
  label: AudioAlpha Episode API
  slug: audioalpha-io-episode-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/audioalpha-io/openapi/audioalpha-io-episode-api-openapi.yml
- filename: audioalpha-io-market-api-openapi.yml
  format: yaml
  label: AudioAlpha Market API
  slug: audioalpha-io-market-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/audioalpha-io/openapi/audioalpha-io-market-api-openapi.yml
- filename: audioalpha-io-personal-api-openapi.yml
  format: yaml
  label: AudioAlpha Personal API
  slug: audioalpha-io-personal-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/audioalpha-io/openapi/audioalpha-io-personal-api-openapi.yml
- filename: audioalpha-io-podcast-api-openapi.yml
  format: yaml
  label: AudioAlpha Podcast API
  slug: audioalpha-io-podcast-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/audioalpha-io/openapi/audioalpha-io-podcast-api-openapi.yml
- filename: audioalpha-io-ticker-api-openapi.yml
  format: yaml
  label: AudioAlpha Ticker API
  slug: audioalpha-io-ticker-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/audioalpha-io/openapi/audioalpha-io-ticker-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  - 0 issue "sectigo.com"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: audioalpha.io
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 17 20:59:46 2027 GMT
  host: audioalpha.io
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 16 22:42:15 2027 GMT
  host: www.audioalpha.io
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: AudioAlpha Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for AudioAlpha, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: AudioAlpha
provider_slug: audioalpha-io
slug: audioalpha-io-domain-security
source_filename: audioalpha-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: audioalpha.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 17 20:59:46 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: www.audioalpha.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 16 22:42:15 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: audioalpha.io\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  - 0 issue \"sectigo.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/audioalpha-io/security/audioalpha-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Finance
- Podcasts
- Transcription
- Market Data
- Company
---
