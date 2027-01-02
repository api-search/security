---
api_specs:
- filename: debitmydata-directory-api-openapi.yml
  format: yaml
  label: Debit My Data Directory API
  slug: debitmydata-directory-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/debitmydata/openapi/debitmydata-directory-api-openapi.yml
- filename: debitmydata-discovery-api-openapi.yml
  format: yaml
  label: Debit My Data Discovery API
  slug: debitmydata-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/debitmydata/openapi/debitmydata-discovery-api-openapi.yml
- filename: debitmydata-donations-api-openapi.yml
  format: yaml
  label: Debit My Data Donations API
  slug: debitmydata-donations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/debitmydata/openapi/debitmydata-donations-api-openapi.yml
- filename: debitmydata-health-api-openapi.yml
  format: yaml
  label: Debit My Data Health API
  slug: debitmydata-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/debitmydata/openapi/debitmydata-health-api-openapi.yml
- filename: debitmydata-identities-api-openapi.yml
  format: yaml
  label: Debit My Data Identities API
  slug: debitmydata-identities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/debitmydata/openapi/debitmydata-identities-api-openapi.yml
- filename: debitmydata-owners-api-openapi.yml
  format: yaml
  label: Debit My Data Owners API
  slug: debitmydata-owners-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/debitmydata/openapi/debitmydata-owners-api-openapi.yml
- filename: debitmydata-payments-api-openapi.yml
  format: yaml
  label: Debit My Data Payments API
  slug: debitmydata-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/debitmydata/openapi/debitmydata-payments-api-openapi.yml
- filename: debitmydata-products-api-openapi.yml
  format: yaml
  label: Debit My Data Products API
  slug: debitmydata-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/debitmydata/openapi/debitmydata-products-api-openapi.yml
- filename: debitmydata-registration-api-openapi.yml
  format: yaml
  label: Debit My Data Registration API
  slug: debitmydata-registration-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/debitmydata/openapi/debitmydata-registration-api-openapi.yml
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
  domain: debitmydata.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 13 00:17:54 2027 GMT
  host: id.debitmydata.io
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
- cert_expires: Feb 13 00:17:54 2027 GMT
  host: api.debitmydata.io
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
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Debit My Data Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Debit My Data, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Debit My Data
provider_slug: debitmydata
slug: debitmydata-domain-security
source_filename: debitmydata-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: id.debitmydata.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 13 00:17:54 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.debitmydata.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 13 00:17:54 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: debitmydata.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/debitmydata/security/debitmydata-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Decentralized Identifier
- Digital Identity
- AI Agents
- Verifiable Credential
---
