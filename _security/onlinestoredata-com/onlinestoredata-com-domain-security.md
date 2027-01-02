---
api_specs:
- filename: onlinestoredata-com-account-api-openapi.yml
  format: yaml
  label: OnlineStoreData Account API
  slug: onlinestoredata-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/onlinestoredata-com/openapi/onlinestoredata-com-account-api-openapi.yml
- filename: onlinestoredata-com-exports-api-openapi.yml
  format: yaml
  label: OnlineStoreData Exports API
  slug: onlinestoredata-com-exports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/onlinestoredata-com/openapi/onlinestoredata-com-exports-api-openapi.yml
- filename: onlinestoredata-com-facets-api-openapi.yml
  format: yaml
  label: OnlineStoreData Facets API
  slug: onlinestoredata-com-facets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/onlinestoredata-com/openapi/onlinestoredata-com-facets-api-openapi.yml
- filename: onlinestoredata-com-stores-api-openapi.yml
  format: yaml
  label: OnlineStoreData Stores API
  slug: onlinestoredata-com-stores-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/onlinestoredata-com/openapi/onlinestoredata-com-stores-api-openapi.yml
- filename: onlinestoredata-com-usage-api-openapi.yml
  format: yaml
  label: OnlineStoreData Usage API
  slug: onlinestoredata-com-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/onlinestoredata-com/openapi/onlinestoredata-com-usage-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-21'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: onlinestoredata.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  1 11:57:57 2027 GMT
  host: www.onlinestoredata.com
  hsts: true
  hsts_max_age: 63072000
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
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: OnlineStoreData Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for OnlineStoreData, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: OnlineStoreData
provider_slug: onlinestoredata-com
slug: onlinestoredata-com-domain-security
source_filename: onlinestoredata-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-21'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.onlinestoredata.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  1 11:57:57 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: onlinestoredata.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-21'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/onlinestoredata-com/security/onlinestoredata-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Data
- Shopify
- E-Commerce
---
