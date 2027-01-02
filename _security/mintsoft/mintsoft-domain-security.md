---
api_specs:
- filename: mintsoft-accounting-api-openapi.yml
  format: yaml
  label: Mintsoft Accounting API
  slug: mintsoft-accounting-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mintsoft/openapi/mintsoft-accounting-api-openapi.yml
- filename: mintsoft-asn-api-openapi.yml
  format: yaml
  label: Mintsoft ASN API
  slug: mintsoft-asn-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mintsoft/openapi/mintsoft-asn-api-openapi.yml
- filename: mintsoft-auth-api-openapi.yml
  format: yaml
  label: Mintsoft Auth API
  slug: mintsoft-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mintsoft/openapi/mintsoft-auth-api-openapi.yml
- filename: mintsoft-batch-api-openapi.yml
  format: yaml
  label: Mintsoft Batch API
  slug: mintsoft-batch-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mintsoft/openapi/mintsoft-batch-api-openapi.yml
- filename: mintsoft-client-api-openapi.yml
  format: yaml
  label: Mintsoft Client API
  slug: mintsoft-client-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mintsoft/openapi/mintsoft-client-api-openapi.yml
- filename: mintsoft-courier-api-openapi.yml
  format: yaml
  label: Mintsoft Courier API
  slug: mintsoft-courier-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mintsoft/openapi/mintsoft-courier-api-openapi.yml
- filename: mintsoft-order-api-openapi.yml
  format: yaml
  label: Mintsoft Order API
  slug: mintsoft-order-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mintsoft/openapi/mintsoft-order-api-openapi.yml
- filename: mintsoft-orderrules-api-openapi.yml
  format: yaml
  label: Mintsoft Order Rules API
  slug: mintsoft-orderrules-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mintsoft/openapi/mintsoft-orderrules-api-openapi.yml
- filename: mintsoft-product-api-openapi.yml
  format: yaml
  label: Mintsoft Product API
  slug: mintsoft-product-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mintsoft/openapi/mintsoft-product-api-openapi.yml
- filename: mintsoft-refdata-api-openapi.yml
  format: yaml
  label: Mintsoft Ref Data API
  slug: mintsoft-refdata-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mintsoft/openapi/mintsoft-refdata-api-openapi.yml
- filename: mintsoft-replenpoint-api-openapi.yml
  format: yaml
  label: Mintsoft Replen Point API
  slug: mintsoft-replenpoint-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mintsoft/openapi/mintsoft-replenpoint-api-openapi.yml
- filename: mintsoft-reports-api-openapi.yml
  format: yaml
  label: Mintsoft Reports API
  slug: mintsoft-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mintsoft/openapi/mintsoft-reports-api-openapi.yml
- filename: mintsoft-return-api-openapi.yml
  format: yaml
  label: Mintsoft Return API
  slug: mintsoft-return-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mintsoft/openapi/mintsoft-return-api-openapi.yml
- filename: mintsoft-warehouse-api-openapi.yml
  format: yaml
  label: Mintsoft Warehouse API
  slug: mintsoft-warehouse-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mintsoft/openapi/mintsoft-warehouse-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: mintsoft.co.uk
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - atlassian
  - google
  - microsoft
hosts:
- cert_expires: Jan 11 23:59:59 2027 GMT
  host: mintsoft.co.uk
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
- cert_expires: Mar  7 01:00:09 2027 GMT
  host: api.mintsoft.co.uk
  hsts: true
  hsts_max_age: 2592000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Mintsoft Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Mintsoft, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.2); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Mintsoft
provider_slug: mintsoft
slug: mintsoft-domain-security
source_filename: mintsoft-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: mintsoft.co.uk\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Jan 11 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.mintsoft.co.uk\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  7 01:00:09 2027 GMT\n  hsts: true\n  hsts_max_age: 2592000\ndomains:\n- domain: mintsoft.co.uk\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - atlassian\n  - google\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/mintsoft/security/mintsoft-domain-security.yml
summary_line: TLSv1.2 · HSTS · DMARC
tags:
- Warehouse
- Logistics
- Software-as-a-Service
- E-Commerce
- Fulfilment
- Company
---
