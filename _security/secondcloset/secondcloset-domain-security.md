---
api_specs:
- filename: secondcloset-labels-api-openapi.yml
  format: yaml
  label: Second Closet Labels API
  slug: secondcloset-labels-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/secondcloset/openapi/secondcloset-labels-api-openapi.yml
- filename: secondcloset-orders-api-openapi.yml
  format: yaml
  label: Second Closet Orders API
  slug: secondcloset-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/secondcloset/openapi/secondcloset-orders-api-openapi.yml
- filename: secondcloset-rates-api-openapi.yml
  format: yaml
  label: Second Closet Rates API
  slug: secondcloset-rates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/secondcloset/openapi/secondcloset-rates-api-openapi.yml
- filename: secondcloset-service-accounts-tokens-api-openapi.yml
  format: yaml
  label: Second Closet Service Accounts & Tokens API
  slug: secondcloset-service-accounts-tokens-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/secondcloset/openapi/secondcloset-service-accounts-tokens-api-openapi.yml
- filename: secondcloset-tracking-api-openapi.yml
  format: yaml
  label: Second Closet Tracking API
  slug: secondcloset-tracking-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/secondcloset/openapi/secondcloset-tracking-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-24'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: secondcloset.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - apple
  - google
  - microsoft
hosts:
- cert_expires: Mar  4 14:46:39 2027 GMT
  host: secondcloset.com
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
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Second Closet Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Second Closet, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Second Closet
provider_slug: secondcloset
slug: secondcloset-domain-security
source_filename: secondcloset-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: secondcloset.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  4 14:46:39 2027 GMT\n  hsts: null\ndomains:\n- domain: secondcloset.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - apple\n  - google\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/secondcloset/security/secondcloset-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Self Storage
- Logistics
- Fulfillment
- Last Mile Delivery
- Canada
---
