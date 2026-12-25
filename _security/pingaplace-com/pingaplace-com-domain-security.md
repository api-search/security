---
api_specs:
- filename: pingaplace-com-answer-api-openapi.yml
  format: yaml
  label: Ping a Place Answer API
  slug: pingaplace-com-answer-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pingaplace-com/openapi/pingaplace-com-answer-api-openapi.yml
- filename: pingaplace-com-ask-api-openapi.yml
  format: yaml
  label: Ping a Place Ask API
  slug: pingaplace-com-ask-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pingaplace-com/openapi/pingaplace-com-ask-api-openapi.yml
- filename: pingaplace-com-compare-api-openapi.yml
  format: yaml
  label: Ping a Place Compare API
  slug: pingaplace-com-compare-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pingaplace-com/openapi/pingaplace-com-compare-api-openapi.yml
- filename: pingaplace-com-coverage-api-openapi.yml
  format: yaml
  label: Ping a Place Coverage API
  slug: pingaplace-com-coverage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pingaplace-com/openapi/pingaplace-com-coverage-api-openapi.yml
- filename: pingaplace-com-places-api-openapi.yml
  format: yaml
  label: Ping a Place Places API
  slug: pingaplace-com-places-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pingaplace-com/openapi/pingaplace-com-places-api-openapi.yml
- filename: pingaplace-com-search-api-openapi.yml
  format: yaml
  label: Ping a Place Search API
  slug: pingaplace-com-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pingaplace-com/openapi/pingaplace-com-search-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-24'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: pingaplace.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 22 00:09:51 2027 GMT
  host: pingaplace.com
  hsts: false
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Ping a Place Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Ping a Place, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Ping a Place
provider_slug: pingaplace-com
slug: pingaplace-com-domain-security
source_filename: pingaplace-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: pingaplace.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 22 00:09:51 2027 GMT\n  hsts: false\ndomains:\n- domain: pingaplace.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/pingaplace-com/security/pingaplace-com-domain-security.yml
summary_line: TLSv1.3
tags:
- Company
- Transit
- Bike Share
- Real-Time Data
- Mobility
- Location Data
- MCP
- Open Data
---
