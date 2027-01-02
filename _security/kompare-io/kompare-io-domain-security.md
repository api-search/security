---
api_specs:
- filename: kompare-io-destinations-api-openapi.yml
  format: yaml
  label: Kompare travel search Destinations API
  slug: kompare-io-destinations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kompare-io/openapi/kompare-io-destinations-api-openapi.yml
- filename: kompare-io-markets-api-openapi.yml
  format: yaml
  label: Kompare travel search Markets API
  slug: kompare-io-markets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kompare-io/openapi/kompare-io-markets-api-openapi.yml
- filename: kompare-io-search-api-openapi.yml
  format: yaml
  label: Kompare travel search Search API
  slug: kompare-io-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kompare-io/openapi/kompare-io-search-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-25'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: kompare.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 10 10:23:01 2027 GMT
  host: kompare.io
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
name: Kompare travel search Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Kompare travel search, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Kompare travel search
provider_slug: kompare-io
slug: kompare-io-domain-security
source_filename: kompare-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: kompare.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 10 10:23:01 2027 GMT\n  hsts: false\ndomains:\n- domain: kompare.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-25'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/kompare-io/security/kompare-io-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Travel
- Travel API
- Travel Search
---
