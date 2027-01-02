---
api_specs:
- filename: teller-accounts-api-openapi.yml
  format: yaml
  label: Teller Accounts API
  slug: teller-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/teller/openapi/teller-accounts-api-openapi.yml
- filename: teller-identity-api-openapi.yml
  format: yaml
  label: Teller Identity API
  slug: teller-identity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/teller/openapi/teller-identity-api-openapi.yml
- filename: teller-institutions-api-openapi.yml
  format: yaml
  label: Teller Institutions API
  slug: teller-institutions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/teller/openapi/teller-institutions-api-openapi.yml
- filename: teller-transactions-api-openapi.yml
  format: yaml
  label: Teller Transactions API
  slug: teller-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/teller/openapi/teller-transactions-api-openapi.yml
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
  domain: teller.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Jan 20 04:10:01 2027 GMT
  host: teller.io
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
- host: api.teller.io
  https: false
  https_record:
    present: false
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Teller Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Teller, probed live across 2 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Teller
provider_slug: teller
slug: teller-domain-security
source_filename: teller-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: teller.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 20 04:10:01 2027 GMT\n  hsts: false\n- host: api.teller.io\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: teller.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/teller/security/teller-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Banking
- Financial Data
- Fintech
- Open Banking
- Transaction
- Unified API
---
