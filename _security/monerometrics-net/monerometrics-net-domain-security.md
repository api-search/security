---
api_specs:
- filename: monerometrics-net-chain-api-openapi.yml
  format: yaml
  label: monerometrics-net Chain API
  slug: monerometrics-net-chain-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/monerometrics-net/openapi/monerometrics-net-chain-api-openapi.yml
- filename: monerometrics-net-mining-pools-api-openapi.yml
  format: yaml
  label: monerometrics-net Mining pools API
  slug: monerometrics-net-mining-pools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/monerometrics-net/openapi/monerometrics-net-mining-pools-api-openapi.yml
- filename: monerometrics-net-network-api-openapi.yml
  format: yaml
  label: monerometrics-net Network API
  slug: monerometrics-net-network-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/monerometrics-net/openapi/monerometrics-net-network-api-openapi.yml
- filename: monerometrics-net-price-and-haveno-api-openapi.yml
  format: yaml
  label: monerometrics-net Price and Haveno API
  slug: monerometrics-net-price-and-haveno-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/monerometrics-net/openapi/monerometrics-net-price-and-haveno-api-openapi.yml
- filename: monerometrics-net-reorgs-and-orphans-api-openapi.yml
  format: yaml
  label: monerometrics-net Reorgs and orphans API
  slug: monerometrics-net-reorgs-and-orphans-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/monerometrics-net/openapi/monerometrics-net-reorgs-and-orphans-api-openapi.yml
- filename: monerometrics-net-service-api-openapi.yml
  format: yaml
  label: monerometrics-net Service API
  slug: monerometrics-net-service-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/monerometrics-net/openapi/monerometrics-net-service-api-openapi.yml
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
  domain: monerometrics.net
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  7 00:29:53 2027 GMT
  host: monerometrics.net
  hsts: true
  hsts_max_age: 15768000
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
- cert_expires: Feb  7 00:29:53 2027 GMT
  host: api.monerometrics.net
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
name: monerometrics-net Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for monerometrics-net, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: monerometrics-net
provider_slug: monerometrics-net
slug: monerometrics-net-domain-security
source_filename: monerometrics-net-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: monerometrics.net\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  7 00:29:53 2027 GMT\n  hsts: true\n  hsts_max_age: 15768000\n- host: api.monerometrics.net\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  7 00:29:53 2027 GMT\n  hsts: null\ndomains:\n- domain: monerometrics.net\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/monerometrics-net/security/monerometrics-net-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
---
