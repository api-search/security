---
api_specs:
- filename: rekki-catalog-api-openapi.yml
  format: yaml
  label: REKKI Catalog API
  slug: rekki-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rekki/openapi/rekki-catalog-api-openapi.yml
- filename: rekki-connect-customers-api-openapi.yml
  format: yaml
  label: REKKI Connect Customers API
  slug: rekki-connect-customers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rekki/openapi/rekki-connect-customers-api-openapi.yml
- filename: rekki-general-api-openapi.yml
  format: yaml
  label: REKKI General API
  slug: rekki-general-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rekki/openapi/rekki-general-api-openapi.yml
- filename: rekki-order-guide-api-openapi.yml
  format: yaml
  label: REKKI Order Guide API
  slug: rekki-order-guide-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rekki/openapi/rekki-order-guide-api-openapi.yml
- filename: rekki-orders-api-openapi.yml
  format: yaml
  label: REKKI Orders API
  slug: rekki-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rekki/openapi/rekki-orders-api-openapi.yml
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
  domain: rekki.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - ahrefs
  - google
  - microsoft
hosts:
- cert_expires: Mar 28 23:59:59 2027 GMT
  host: rekki.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
- cert_expires: Mar 28 23:59:59 2027 GMT
  host: api.rekki.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: REKKI Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for REKKI, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.2); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: REKKI
provider_slug: rekki
slug: rekki-domain-security
source_filename: rekki-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: rekki.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Mar 28 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.rekki.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Mar 28 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: rekki.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - ahrefs\n  - google\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/rekki/security/rekki-domain-security.yml
summary_line: TLSv1.2 · HSTS · DMARC
tags:
- Company
- Food
- Wholesale
- Ordering
- Restaurant
- Supply Chain
- Catalog
- Order
- E-Commerce
---
