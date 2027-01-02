---
api_specs:
- filename: lrcmux-compatibility-api-openapi.yml
  format: yaml
  label: LRCMux Compatibility API
  slug: lrcmux-compatibility-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lrcmux/openapi/lrcmux-compatibility-api-openapi.yml
- filename: lrcmux-lyrics-api-openapi.yml
  format: yaml
  label: LRCMux Lyrics API
  slug: lrcmux-lyrics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lrcmux/openapi/lrcmux-lyrics-api-openapi.yml
- filename: lrcmux-meta-api-openapi.yml
  format: yaml
  label: LRCMux Meta API
  slug: lrcmux-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lrcmux/openapi/lrcmux-meta-api-openapi.yml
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
  domain: lrcmux.dev
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 30 13:05:09 2027 GMT
  host: lrcmux.dev
  hsts: false
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Jan 30 13:05:09 2027 GMT
  host: api.lrcmux.dev
  hsts: false
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: LRCMux Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for LRCMux, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: LRCMux
provider_slug: lrcmux
slug: lrcmux-domain-security
source_filename: lrcmux-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: lrcmux.dev\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 30 13:05:09 2027 GMT\n  hsts: false\n- host: api.lrcmux.dev\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 30 13:05:09 2027 GMT\n  hsts: false\ndomains:\n- domain: lrcmux.dev\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/lrcmux/security/lrcmux-domain-security.yml
summary_line: TLSv1.3
tags:
- Lyrics
- Music
- Free
- No Auth
---
