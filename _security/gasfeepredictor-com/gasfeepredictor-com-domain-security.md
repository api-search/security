---
api_specs:
- filename: gasfeepredictor-com-l2-api-openapi.yml
  format: yaml
  label: Gas Fee Predictor L2 API
  slug: gasfeepredictor-com-l2-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gasfeepredictor-com/openapi/gasfeepredictor-com-l2-api-openapi.yml
- filename: gasfeepredictor-com-mainnet-api-openapi.yml
  format: yaml
  label: Gas Fee Predictor Mainnet API
  slug: gasfeepredictor-com-mainnet-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gasfeepredictor-com/openapi/gasfeepredictor-com-mainnet-api-openapi.yml
- filename: gasfeepredictor-com-price-api-openapi.yml
  format: yaml
  label: Gas Fee Predictor Price API
  slug: gasfeepredictor-com-price-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gasfeepredictor-com/openapi/gasfeepredictor-com-price-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: gasfeepredictor.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Mar  2 23:21:13 2027 GMT
  host: gasfeepredictor.com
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
- cert_expires: Feb 25 04:20:52 2027 GMT
  host: api.gasfeepredictor.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Gas Fee Predictor Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Gas Fee Predictor, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Gas Fee Predictor
provider_slug: gasfeepredictor-com
slug: gasfeepredictor-com-domain-security
source_filename: gasfeepredictor-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: gasfeepredictor.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  2 23:21:13 2027 GMT\n  hsts: false\n- host: api.gasfeepredictor.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 25 04:20:52 2027 GMT\n  hsts: false\ndomains:\n- domain: gasfeepredictor.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/gasfeepredictor-com/security/gasfeepredictor-com-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Ethereum
- Gas
- Utility
- Free
---
