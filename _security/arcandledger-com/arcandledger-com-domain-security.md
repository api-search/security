---
api_specs:
- filename: arcandledger-com-deadlines-api-openapi.yml
  format: yaml
  label: arcandledger-com Deadlines API
  slug: arcandledger-com-deadlines-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arcandledger-com/openapi/arcandledger-com-deadlines-api-openapi.yml
- filename: arcandledger-com-interest-rates-api-openapi.yml
  format: yaml
  label: arcandledger-com Interest Rates API
  slug: arcandledger-com-interest-rates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arcandledger-com/openapi/arcandledger-com-interest-rates-api-openapi.yml
- filename: arcandledger-com-notices-api-openapi.yml
  format: yaml
  label: arcandledger-com Notices API
  slug: arcandledger-com-notices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arcandledger-com/openapi/arcandledger-com-notices-api-openapi.yml
- filename: arcandledger-com-openapi-json-api-openapi.yml
  format: yaml
  label: arcandledger-com Openapi.json API
  slug: arcandledger-com-openapi-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arcandledger-com/openapi/arcandledger-com-openapi-json-api-openapi.yml
- filename: arcandledger-com-tax-documents-api-openapi.yml
  format: yaml
  label: arcandledger-com Tax Documents API
  slug: arcandledger-com-tax-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arcandledger-com/openapi/arcandledger-com-tax-documents-api-openapi.yml
- filename: arcandledger-com-tax-parameters-api-openapi.yml
  format: yaml
  label: arcandledger-com Tax Parameters API
  slug: arcandledger-com-tax-parameters-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arcandledger-com/openapi/arcandledger-com-tax-parameters-api-openapi.yml
- filename: arcandledger-com-vintages-api-openapi.yml
  format: yaml
  label: arcandledger-com Vintages API
  slug: arcandledger-com-vintages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arcandledger-com/openapi/arcandledger-com-vintages-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: arcandledger.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 28 08:32:56 2027 GMT
  host: arcandledger.com
  hsts: true
  hsts_max_age: 15552000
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
- cert_expires: Jan 29 13:47:19 2027 GMT
  host: www.arcandledger.com
  hsts: true
  hsts_max_age: 15552000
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
- cert_expires: Feb 25 06:17:35 2027 GMT
  host: api.arcandledger.com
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
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: arcandledger-com Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for arcandledger-com, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: arcandledger-com
provider_slug: arcandledger-com
slug: arcandledger-com-domain-security
source_filename: arcandledger-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: arcandledger.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 28 08:32:56 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\n- host: www.arcandledger.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 29 13:47:19 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\n- host: api.arcandledger.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 25 06:17:35 2027 GMT\n  hsts: null\ndomains:\n- domain: arcandledger.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all:\
  \ ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/arcandledger-com/security/arcandledger-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Accounting
- Tax
- Bookkeeping
- Financial Services
- Los Angeles
---
