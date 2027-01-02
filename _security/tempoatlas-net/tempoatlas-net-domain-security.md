---
api_specs:
- filename: tempoatlas-net-entities-api-openapi.yml
  format: yaml
  label: TempoAtlas Entities API
  slug: tempoatlas-net-entities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tempoatlas-net/openapi/tempoatlas-net-entities-api-openapi.yml
- filename: tempoatlas-net-jobs-api-openapi.yml
  format: yaml
  label: TempoAtlas Jobs API
  slug: tempoatlas-net-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tempoatlas-net/openapi/tempoatlas-net-jobs-api-openapi.yml
- filename: tempoatlas-net-metrics-api-openapi.yml
  format: yaml
  label: TempoAtlas Metrics API
  slug: tempoatlas-net-metrics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tempoatlas-net/openapi/tempoatlas-net-metrics-api-openapi.yml
- filename: tempoatlas-net-search-api-openapi.yml
  format: yaml
  label: TempoAtlas Search API
  slug: tempoatlas-net-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tempoatlas-net/openapi/tempoatlas-net-search-api-openapi.yml
- filename: tempoatlas-net-validators-api-openapi.yml
  format: yaml
  label: TempoAtlas Validators API
  slug: tempoatlas-net-validators-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tempoatlas-net/openapi/tempoatlas-net-validators-api-openapi.yml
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
  domain: tempoatlas.net
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 20 20:38:38 2027 GMT
  host: tempoatlas.net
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
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: TempoAtlas Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for TempoAtlas, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: TempoAtlas
provider_slug: tempoatlas-net
slug: tempoatlas-net-domain-security
source_filename: tempoatlas-net-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: tempoatlas.net\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 20 20:38:38 2027 GMT\n  hsts: false\ndomains:\n- domain: tempoatlas.net\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/tempoatlas-net/security/tempoatlas-net-domain-security.yml
summary_line: TLSv1.3
tags:
- Company
---
