---
api_specs:
- filename: huntington-bancshares-accounts-api-openapi.yml
  format: yaml
  label: Huntington Bancshares Accounts API
  slug: huntington-bancshares-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/huntington-bancshares/openapi/huntington-bancshares-accounts-api-openapi.yml
- filename: huntington-bancshares-payments-api-openapi.yml
  format: yaml
  label: Huntington Bancshares Payments API
  slug: huntington-bancshares-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/huntington-bancshares/openapi/huntington-bancshares-payments-api-openapi.yml
- filename: huntington-bancshares-transactions-api-openapi.yml
  format: yaml
  label: Huntington Bancshares Transactions API
  slug: huntington-bancshares-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/huntington-bancshares/openapi/huntington-bancshares-transactions-api-openapi.yml
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: huntington.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: true
  txt_verifications:
  - adobe
  - anthropic
  - apple
  - atlassian
  - cisco
  - docusign
  - facebook
  - google
  - microsoft
hosts:
- host: hnbdevportal.huntington.com
  https: false
  https_record:
    present: false
- cert_expires: Apr 10 23:59:59 2027 GMT
  host: www.huntington.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 27 23:59:59 2027 GMT
  host: api.huntington.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Huntington Bancshares Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Huntington Bancshares, probed live across 3 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Huntington Bancshares
provider_slug: huntington-bancshares
slug: huntington-bancshares-domain-security
source_filename: huntington-bancshares-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: hnbdevportal.huntington.com\n  https_record:\n    present: false\n  https: false\n- host: www.huntington.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 10 23:59:59 2027 GMT\n  hsts: null\n- host: api.huntington.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 27 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: huntington.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - adobe\n  - anthropic\n  - apple\n  - atlassian\n  - cisco\n  - docusign\n  - facebook\n  - google\n  - microsoft\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: true\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/huntington-bancshares/security/huntington-bancshares-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Banking
- ERP Integration
- Open Banking
- Payments
- Treasury
- Fortune 1000
---
