---
api_specs:
- filename: productionlist-com-companies-api-openapi.yml
  format: yaml
  label: Production List Companies API
  slug: productionlist-com-companies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/productionlist-com/openapi/productionlist-com-companies-api-openapi.yml
- filename: productionlist-com-productions-api-openapi.yml
  format: yaml
  label: Production List Productions API
  slug: productionlist-com-productions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/productionlist-com/openapi/productionlist-com-productions-api-openapi.yml
- filename: productionlist-com-taxonomies-api-openapi.yml
  format: yaml
  label: Production List Taxonomies API
  slug: productionlist-com-taxonomies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/productionlist-com/openapi/productionlist-com-taxonomies-api-openapi.yml
- filename: productionlist-com-weekly-edition-api-openapi.yml
  format: yaml
  label: Production List Weekly Edition API
  slug: productionlist-com-weekly-edition-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/productionlist-com/openapi/productionlist-com-weekly-edition-api-openapi.yml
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
  domain: productionlist.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - stripe
hosts:
- cert_expires: Feb 27 02:19:03 2027 GMT
  host: productionlist.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 26 12:46:34 2027 GMT
  host: www.productionlist.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 16 13:01:03 2027 GMT
  host: api.productionlist.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Production List Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Production List, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Production List
provider_slug: productionlist-com
slug: productionlist-com-domain-security
source_filename: productionlist-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: productionlist.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 27 02:19:03 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: www.productionlist.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 26 12:46:34 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.productionlist.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 16 13:01:03 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: productionlist.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - stripe\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked:\
  \ '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/productionlist-com/security/productionlist-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Film
- Television
- Production
- Directory
- Entertainment
---
