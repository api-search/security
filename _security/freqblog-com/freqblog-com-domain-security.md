---
api_specs:
- filename: freqblog-com-audio-api-openapi.yml
  format: yaml
  label: freqblog-com Audio API
  slug: freqblog-com-audio-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/freqblog-com/openapi/freqblog-com-audio-api-openapi.yml
- filename: freqblog-com-backfill-api-openapi.yml
  format: yaml
  label: freqblog-com Backfill API
  slug: freqblog-com-backfill-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/freqblog-com/openapi/freqblog-com-backfill-api-openapi.yml
- filename: freqblog-com-catalog-api-openapi.yml
  format: yaml
  label: freqblog-com Catalog API
  slug: freqblog-com-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/freqblog-com/openapi/freqblog-com-catalog-api-openapi.yml
- filename: freqblog-com-me-api-openapi.yml
  format: yaml
  label: freqblog-com Me API
  slug: freqblog-com-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/freqblog-com/openapi/freqblog-com-me-api-openapi.yml
- filename: freqblog-com-request-free-key-api-openapi.yml
  format: yaml
  label: freqblog-com Request Free Key API
  slug: freqblog-com-request-free-key-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/freqblog-com/openapi/freqblog-com-request-free-key-api-openapi.yml
- filename: freqblog-com-spotify-compat-api-openapi.yml
  format: yaml
  label: freqblog-com Spotify Compat API
  slug: freqblog-com-spotify-compat-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/freqblog-com/openapi/freqblog-com-spotify-compat-api-openapi.yml
- filename: freqblog-com-system-api-openapi.yml
  format: yaml
  label: freqblog-com System API
  slug: freqblog-com-system-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/freqblog-com/openapi/freqblog-com-system-api-openapi.yml
- filename: freqblog-com-utility-api-openapi.yml
  format: yaml
  label: freqblog-com Utility API
  slug: freqblog-com-utility-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/freqblog-com/openapi/freqblog-com-utility-api-openapi.yml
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
  domain: freqblog.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 15 19:43:47 2027 GMT
  host: freqblog.com
  hsts: true
  hsts_max_age: 31536000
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
- cert_expires: Feb 15 19:43:47 2027 GMT
  host: api.freqblog.com
  hsts: null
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
name: freqblog-com Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for freqblog-com, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: freqblog-com
provider_slug: freqblog-com
slug: freqblog-com-domain-security
source_filename: freqblog-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: freqblog.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 15 19:43:47 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.freqblog.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 15 19:43:47 2027 GMT\n  hsts: null\ndomains:\n- domain: freqblog.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/freqblog-com/security/freqblog-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Music
- Audio
- Metadata
---
