---
api_specs:
- filename: xestando-com-accounting-v-1-controller-api-openapi.yml
  format: yaml
  label: Xestando Accounting V 1 Controller API
  slug: xestando-com-accounting-v-1-controller-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xestando-com/openapi/xestando-com-accounting-v-1-controller-api-openapi.yml
- filename: xestando-com-capabilities-v-1-controller-api-openapi.yml
  format: yaml
  label: Xestando Capabilities V 1 Controller API
  slug: xestando-com-capabilities-v-1-controller-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xestando-com/openapi/xestando-com-capabilities-v-1-controller-api-openapi.yml
- filename: xestando-com-documents-v-1-controller-api-openapi.yml
  format: yaml
  label: Xestando Documents V 1 Controller API
  slug: xestando-com-documents-v-1-controller-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xestando-com/openapi/xestando-com-documents-v-1-controller-api-openapi.yml
- filename: xestando-com-expenses-v-1-controller-api-openapi.yml
  format: yaml
  label: Xestando Expenses V 1 Controller API
  slug: xestando-com-expenses-v-1-controller-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xestando-com/openapi/xestando-com-expenses-v-1-controller-api-openapi.yml
- filename: xestando-com-invoices-v-1-controller-api-openapi.yml
  format: yaml
  label: Xestando Invoices V 1 Controller API
  slug: xestando-com-invoices-v-1-controller-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xestando-com/openapi/xestando-com-invoices-v-1-controller-api-openapi.yml
- filename: xestando-com-operations-v-1-controller-api-openapi.yml
  format: yaml
  label: Xestando Operations V 1 Controller API
  slug: xestando-com-operations-v-1-controller-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xestando-com/openapi/xestando-com-operations-v-1-controller-api-openapi.yml
- filename: xestando-com-parties-v-1-controller-api-openapi.yml
  format: yaml
  label: Xestando Parties V 1 Controller API
  slug: xestando-com-parties-v-1-controller-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xestando-com/openapi/xestando-com-parties-v-1-controller-api-openapi.yml
- filename: xestando-com-signatures-v-1-controller-api-openapi.yml
  format: yaml
  label: Xestando Signatures V 1 Controller API
  slug: xestando-com-signatures-v-1-controller-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xestando-com/openapi/xestando-com-signatures-v-1-controller-api-openapi.yml
- filename: xestando-com-usage-invoices-v-1-controller-api-openapi.yml
  format: yaml
  label: Xestando Usage Invoices V 1 Controller API
  slug: xestando-com-usage-invoices-v-1-controller-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xestando-com/openapi/xestando-com-usage-invoices-v-1-controller-api-openapi.yml
- filename: xestando-com-usage-plans-v-1-controller-api-openapi.yml
  format: yaml
  label: Xestando Usage Plans V 1 Controller API
  slug: xestando-com-usage-plans-v-1-controller-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xestando-com/openapi/xestando-com-usage-plans-v-1-controller-api-openapi.yml
- filename: xestando-com-usage-records-v-1-controller-api-openapi.yml
  format: yaml
  label: Xestando Usage Records V 1 Controller API
  slug: xestando-com-usage-records-v-1-controller-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xestando-com/openapi/xestando-com-usage-records-v-1-controller-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: xestando.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  2 10:23:50 2027 GMT
  host: xestando.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 15 12:09:30 2027 GMT
  host: api.xestando.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Xestando Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Xestando, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Xestando
provider_slug: xestando-com
slug: xestando-com-domain-security
source_filename: xestando-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: xestando.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  2 10:23:50 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.xestando.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 15 12:09:30 2027 GMT\n  hsts: null\ndomains:\n- domain: xestando.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/xestando-com/security/xestando-com-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Company
- Software-as-a-Service
- Business Management
- Invoicing
- Time Tracking
---
