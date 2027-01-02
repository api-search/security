---
api_specs:
- filename: immix-account-addresses-api-openapi.yml
  format: yaml
  label: IMMIX Account addresses API
  slug: immix-account-addresses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/immix/openapi/immix-account-addresses-api-openapi.yml
- filename: immix-account-balances-api-openapi.yml
  format: yaml
  label: IMMIX Account balances API
  slug: immix-account-balances-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/immix/openapi/immix-account-balances-api-openapi.yml
- filename: immix-accounts-api-openapi.yml
  format: yaml
  label: IMMIX Accounts API
  slug: immix-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/immix/openapi/immix-accounts-api-openapi.yml
- filename: immix-algos-api-openapi.yml
  format: yaml
  label: IMMIX Algos API
  slug: immix-algos-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/immix/openapi/immix-algos-api-openapi.yml
- filename: immix-asset-policies-api-openapi.yml
  format: yaml
  label: IMMIX Asset policies API
  slug: immix-asset-policies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/immix/openapi/immix-asset-policies-api-openapi.yml
- filename: immix-assets-api-openapi.yml
  format: yaml
  label: IMMIX Assets API
  slug: immix-assets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/immix/openapi/immix-assets-api-openapi.yml
- filename: immix-chain-policies-api-openapi.yml
  format: yaml
  label: IMMIX Chain policies API
  slug: immix-chain-policies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/immix/openapi/immix-chain-policies-api-openapi.yml
- filename: immix-credentials-api-openapi.yml
  format: yaml
  label: IMMIX Credentials API
  slug: immix-credentials-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/immix/openapi/immix-credentials-api-openapi.yml
- filename: immix-enquiry-api-openapi.yml
  format: yaml
  label: IMMIX Enquiry API
  slug: immix-enquiry-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/immix/openapi/immix-enquiry-api-openapi.yml
- filename: immix-executions-api-openapi.yml
  format: yaml
  label: IMMIX Executions API
  slug: immix-executions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/immix/openapi/immix-executions-api-openapi.yml
- filename: immix-instruments-api-openapi.yml
  format: yaml
  label: IMMIX Instruments API
  slug: immix-instruments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/immix/openapi/immix-instruments-api-openapi.yml
- filename: immix-operations-api-openapi.yml
  format: yaml
  label: IMMIX Operations API
  slug: immix-operations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/immix/openapi/immix-operations-api-openapi.yml
- filename: immix-orders-api-openapi.yml
  format: yaml
  label: IMMIX Orders API
  slug: immix-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/immix/openapi/immix-orders-api-openapi.yml
- filename: immix-portfolios-api-openapi.yml
  format: yaml
  label: IMMIX Portfolios API
  slug: immix-portfolios-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/immix/openapi/immix-portfolios-api-openapi.yml
- filename: immix-trading-policies-api-openapi.yml
  format: yaml
  label: IMMIX Trading policies API
  slug: immix-trading-policies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/immix/openapi/immix-trading-policies-api-openapi.yml
- filename: immix-users-api-openapi.yml
  format: yaml
  label: IMMIX Users API
  slug: immix-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/immix/openapi/immix-users-api-openapi.yml
- filename: immix-venues-api-openapi.yml
  format: yaml
  label: IMMIX Venues API
  slug: immix-venues-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/immix/openapi/immix-venues-api-openapi.yml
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
  domain: immix.xyz
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb  8 15:19:03 2027 GMT
  host: immix.xyz
  hsts: true
  hsts_max_age: 31536000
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
- cert_expires: Feb 24 03:26:15 2027 GMT
  host: api.immix.xyz
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: IMMIX Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for IMMIX, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: IMMIX
provider_slug: immix
slug: immix-domain-security
source_filename: immix-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: immix.xyz\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  8 15:19:03 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.immix.xyz\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 24 03:26:15 2027 GMT\n  hsts: null\ndomains:\n- domain: immix.xyz\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications: []\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/immix/security/immix-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Fintech
- Stablecoins
- Foreign Exchange
- Artificial Intelligence
---
