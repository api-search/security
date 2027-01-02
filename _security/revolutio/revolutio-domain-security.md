---
api_specs:
- filename: revolutio-combined-hazard-api-openapi.yml
  format: yaml
  label: Revolutio Combined Hazard API
  slug: revolutio-combined-hazard-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/revolutio/openapi/revolutio-combined-hazard-api-openapi.yml
- filename: revolutio-seismic-api-openapi.yml
  format: yaml
  label: Revolutio Seismic API
  slug: revolutio-seismic-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/revolutio/openapi/revolutio-seismic-api-openapi.yml
- filename: revolutio-snow-and-ice-api-openapi.yml
  format: yaml
  label: Revolutio Snow And Ice API
  slug: revolutio-snow-and-ice-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/revolutio/openapi/revolutio-snow-and-ice-api-openapi.yml
- filename: revolutio-wind-api-openapi.yml
  format: yaml
  label: Revolutio Wind API
  slug: revolutio-wind-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/revolutio/openapi/revolutio-wind-api-openapi.yml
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
  domain: revolutio.com.au
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 17 23:38:56 2027 GMT
  host: www.revolutio.com.au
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
- cert_expires: Feb 17 10:16:20 2027 GMT
  host: api.revolutio.com.au
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Revolutio Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Revolutio, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Revolutio
provider_slug: revolutio
slug: revolutio-domain-security
source_filename: revolutio-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.revolutio.com.au\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 17 23:38:56 2027 GMT\n  hsts: false\n- host: api.revolutio.com.au\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 17 10:16:20 2027 GMT\n  hsts: null\ndomains:\n- domain: revolutio.com.au\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/revolutio/security/revolutio-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Engineering
- Hazard
- Weather
- Structural Engineering
- Wind Analysis
- Construction
---
