---
api_specs:
- filename: ingram-micro-catalog-api-openapi.yml
  format: yaml
  label: ingram-micro Catalog API
  slug: ingram-micro-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ingram-micro/openapi/ingram-micro-catalog-api-openapi.yml
- filename: ingram-micro-inventory-api-openapi.yml
  format: yaml
  label: ingram-micro Inventory API
  slug: ingram-micro-inventory-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ingram-micro/openapi/ingram-micro-inventory-api-openapi.yml
- filename: ingram-micro-orders-api-openapi.yml
  format: yaml
  label: ingram-micro Orders API
  slug: ingram-micro-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ingram-micro/openapi/ingram-micro-orders-api-openapi.yml
- filename: ingram-micro-pricing-api-openapi.yml
  format: yaml
  label: ingram-micro Pricing API
  slug: ingram-micro-pricing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ingram-micro/openapi/ingram-micro-pricing-api-openapi.yml
- filename: ingram-micro-shipments-api-openapi.yml
  format: yaml
  label: ingram-micro Shipments API
  slug: ingram-micro-shipments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ingram-micro/openapi/ingram-micro-shipments-api-openapi.yml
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
  domain: ingrammicro.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - atlassian
  - docusign
  - dropbox
  - facebook
  - google
  - miro
hosts:
- cert_expires: Jun 30 23:59:59 2027 GMT
  host: ingrammicro.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
- cert_expires: Jun 30 23:59:59 2027 GMT
  host: developer.ingrammicro.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
- cert_expires: Apr 21 23:59:59 2027 GMT
  host: api.ingrammicro.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Ingram Micro Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Ingram Micro, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.2); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Ingram Micro
provider_slug: ingram-micro
slug: ingram-micro-domain-security
source_filename: ingram-micro-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: ingrammicro.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Jun 30 23:59:59 2027 GMT\n  hsts: null\n- host: developer.ingrammicro.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Jun 30 23:59:59 2027 GMT\n  hsts: null\n- host: api.ingrammicro.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Apr 21 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: ingrammicro.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - atlassian\n  - docusign\n  - dropbox\n  - facebook\n  - google\n  - miro\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n\
  \    published: false\n"
source_yaml_url: https://artifacts.apis.io/ingram-micro/security/ingram-micro-domain-security.yml
summary_line: TLSv1.2 · DMARC
tags:
- Fortune 100
---
