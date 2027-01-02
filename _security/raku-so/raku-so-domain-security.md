---
api_specs:
- filename: raku-so-entities-api-openapi.yml
  format: yaml
  label: Raku Entities API
  slug: raku-so-entities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/raku-so/openapi/raku-so-entities-api-openapi.yml
- filename: raku-so-memories-api-openapi.yml
  format: yaml
  label: Raku Memories API
  slug: raku-so-memories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/raku-so/openapi/raku-so-memories-api-openapi.yml
- filename: raku-so-search-api-openapi.yml
  format: yaml
  label: Raku Search API
  slug: raku-so-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/raku-so/openapi/raku-so-search-api-openapi.yml
- filename: raku-so-system-api-openapi.yml
  format: yaml
  label: Raku System API
  slug: raku-so-system-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/raku-so/openapi/raku-so-system-api-openapi.yml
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
  domain: raku.so
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - microsoft
hosts:
- cert_expires: Feb 27 01:35:42 2027 GMT
  host: raku.so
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
- cert_expires: Mar  5 11:37:10 2027 GMT
  host: api.raku.so
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Raku Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Raku, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Raku
provider_slug: raku-so
slug: raku-so-domain-security
source_filename: raku-so-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: raku.so\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 27 01:35:42 2027 GMT\n  hsts: false\n- host: api.raku.so\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  5 11:37:10 2027 GMT\n  hsts: null\ndomains:\n- domain: raku.so\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - microsoft\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/raku-so/security/raku-so-domain-security.yml
summary_line: TLSv1.3
tags:
- Artificial Intelligence
- Visual Inspection
- Platform
- Enterprise
- Australia
---
