---
api_specs:
- filename: suno-lyrics-api-openapi.yml
  format: yaml
  label: Suno Lyrics API
  slug: suno-lyrics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/suno/openapi/suno-lyrics-api-openapi.yml
- filename: suno-music-api-openapi.yml
  format: yaml
  label: Suno Music API
  slug: suno-music-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/suno/openapi/suno-music-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-12'
    published: false
  dnssec: false
  domain: suno.com
  spf: true
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-12'
    published: false
  dnssec: false
  domain: sunoapi.org
  spf: true
hosts:
- cert_expires: Mar  4 03:04:54 2027 GMT
  host: suno.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
- cert_expires: Feb  9 01:18:38 2027 GMT
  host: docs.sunoapi.org
  hsts: false
  https: true
  tls_version: TLSv1.3
- cert_expires: Feb 18 03:36:34 2027 GMT
  host: api.sunoapi.org
  hsts: null
  https: true
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Suno, Inc. Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Suno, Inc., probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Suno, Inc.
provider_slug: suno
slug: suno-domain-security
source_filename: suno-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-12'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: suno.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  4 03:04:54 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.sunoapi.org\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  9 01:18:38 2027 GMT\n  hsts: false\n- host: api.sunoapi.org\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 18 03:36:34 2027 GMT\n  hsts: null\ndomains:\n- domain: suno.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-12'\n    published: false\n- domain: sunoapi.org\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-12'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/suno/security/suno-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Artificial Intelligence
- Music Generation
- Audio
- Generative
- Text-to-Speech
- Music
---
