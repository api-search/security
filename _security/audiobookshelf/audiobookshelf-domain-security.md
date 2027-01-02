---
api_specs:
- filename: audiobookshelf-openapi-generated.yml
  format: yaml
  label: Audiobookshelf API
  slug: audiobookshelf-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/audiobookshelf/openapi/_ae-authored/audiobookshelf-openapi-generated.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: audiobookshelf.org
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Mar 16 19:13:49 2027 GMT
  host: audiobookshelf.org
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 23 21:00:18 2027 GMT
  host: api.audiobookshelf.org
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Audiobookshelf Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Audiobookshelf, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF absent, DMARC absent.'
provider_name: Audiobookshelf
provider_slug: audiobookshelf
slug: audiobookshelf-domain-security
source_filename: audiobookshelf-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: audiobookshelf.org\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 16 19:13:49 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.audiobookshelf.org\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 23 21:00:18 2027 GMT\n  hsts: false\ndomains:\n- domain: audiobookshelf.org\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/audiobookshelf/security/audiobookshelf-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC
tags:
- Company
- Self-Hosted
- Audiobooks
- Podcasts
- Media Server
---
