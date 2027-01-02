---
api_specs:
- filename: mockaroo-datasets-api-openapi.yml
  format: yaml
  label: Mockaroo Datasets API
  slug: mockaroo-datasets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mockaroo/openapi/mockaroo-datasets-api-openapi.yml
- filename: mockaroo-downloads-api-openapi.yml
  format: yaml
  label: Mockaroo Downloads API
  slug: mockaroo-downloads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mockaroo/openapi/mockaroo-downloads-api-openapi.yml
- filename: mockaroo-generate-api-openapi.yml
  format: yaml
  label: Mockaroo Generate API
  slug: mockaroo-generate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mockaroo/openapi/mockaroo-generate-api-openapi.yml
- filename: mockaroo-types-api-openapi.yml
  format: yaml
  label: Mockaroo Types API
  slug: mockaroo-types-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mockaroo/openapi/mockaroo-types-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "comodoca.com"
  - 0 issue "digicert.com; cansignhttpexchanges=yes"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  - 0 issue "ssl.com"
  - 0 issuewild "comodoca.com"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: mockaroo.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 14 00:57:28 2027 GMT
  host: www.mockaroo.com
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
- cert_expires: Feb 14 00:57:28 2027 GMT
  host: api.mockaroo.com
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
name: Mockaroo Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Mockaroo, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=none).'
provider_name: Mockaroo
provider_slug: mockaroo
slug: mockaroo-domain-security
source_filename: mockaroo-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.mockaroo.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 14 00:57:28 2027 GMT\n  hsts: false\n- host: api.mockaroo.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 14 00:57:28 2027 GMT\n  hsts: null\ndomains:\n- domain: mockaroo.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"comodoca.com\"\n  - 0 issue \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issue \"ssl.com\"\n  - 0 issuewild \"comodoca.com\"\n  spf: false\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n\
  \  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/mockaroo/security/mockaroo-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Test Data
- Mock Data
- API Mocking
- Data Generation
- Developer Tools
- QA Testing
- Realistic Data
- Schema
- Datasets
- Public APIs
---
