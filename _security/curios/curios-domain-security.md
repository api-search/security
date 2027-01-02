---
api_specs:
- filename: curios-collections-api-openapi.yml
  format: yaml
  label: Curios Collections API
  slug: curios-collections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/curios/openapi/curios-collections-api-openapi.yml
- filename: curios-contracts-api-openapi.yml
  format: yaml
  label: Curios Contracts API
  slug: curios-contracts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/curios/openapi/curios-contracts-api-openapi.yml
- filename: curios-customers-api-openapi.yml
  format: yaml
  label: Curios Customers API
  slug: curios-customers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/curios/openapi/curios-customers-api-openapi.yml
- filename: curios-listings-api-openapi.yml
  format: yaml
  label: Curios Listings API
  slug: curios-listings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/curios/openapi/curios-listings-api-openapi.yml
- filename: curios-orders-api-openapi.yml
  format: yaml
  label: Curios Orders API
  slug: curios-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/curios/openapi/curios-orders-api-openapi.yml
- filename: curios-projects-api-openapi.yml
  format: yaml
  label: Curios Projects API
  slug: curios-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/curios/openapi/curios-projects-api-openapi.yml
- filename: curios-tokens-api-openapi.yml
  format: yaml
  label: Curios Tokens API
  slug: curios-tokens-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/curios/openapi/curios-tokens-api-openapi.yml
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: curios.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - apple
  - google
  - stripe
hosts:
- cert_expires: Mar  6 16:16:30 2027 GMT
  host: www.curios.com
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
- cert_expires: Mar  9 19:59:52 2027 GMT
  host: content.curios.com
  hsts: null
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Jan 17 23:29:37 2027 GMT
  host: marketplace-api.curios.com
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
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Curios Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Curios, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Curios
provider_slug: curios
slug: curios-domain-security
source_filename: curios-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.curios.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  6 16:16:30 2027 GMT\n  hsts: false\n- host: content.curios.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  9 19:59:52 2027 GMT\n  hsts: null\n- host: marketplace-api.curios.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 17 23:29:37 2027 GMT\n  hsts: false\ndomains:\n- domain: curios.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - apple\n  - google\n  - stripe\n  mx: 5\n  null_mx:\
  \ false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/curios/security/curios-domain-security.yml
summary_line: TLSv1.3 · DNSSEC · DMARC
tags:
- Company
- Marketplace
- Web3
- Creators
---
