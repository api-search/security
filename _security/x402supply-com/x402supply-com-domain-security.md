---
api_specs:
- filename: x402supply-com-chess-eval-api-openapi.yml
  format: yaml
  label: x402supply-com Chess Eval API
  slug: x402supply-com-chess-eval-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/x402supply-com/openapi/x402supply-com-chess-eval-api-openapi.yml
- filename: x402supply-com-endpoint-diligence-api-openapi.yml
  format: yaml
  label: x402supply-com Endpoint Diligence API
  slug: x402supply-com-endpoint-diligence-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/x402supply-com/openapi/x402supply-com-endpoint-diligence-api-openapi.yml
- filename: x402supply-com-entity-resolve-api-openapi.yml
  format: yaml
  label: x402supply-com Entity Resolve API
  slug: x402supply-com-entity-resolve-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/x402supply-com/openapi/x402supply-com-entity-resolve-api-openapi.yml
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
  domain: x402supply.com
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 11 11:04:59 2027 GMT
  host: x402supply.com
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
- cert_expires: Feb  9 18:44:36 2027 GMT
  host: chess-eval.x402supply.com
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
- cert_expires: Feb  8 05:28:25 2027 GMT
  host: diligence.x402supply.com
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
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: x402supply-com Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for x402supply-com, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: x402supply-com
provider_slug: x402supply-com
slug: x402supply-com-domain-security
source_filename: x402supply-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: x402supply.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 11 11:04:59 2027 GMT\n  hsts: false\n- host: chess-eval.x402supply.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  9 18:44:36 2027 GMT\n  hsts: false\n- host: diligence.x402supply.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  8 05:28:25 2027 GMT\n  hsts: false\ndomains:\n- domain: x402supply.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n\
  \  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/x402supply-com/security/x402supply-com-domain-security.yml
summary_line: TLSv1.3
tags:
- Company
- Artificial Intelligence
- Pay-per-call
- Blockchain
- Tools
---
