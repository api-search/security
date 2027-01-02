---
api_specs:
- filename: productclank-com-content-api-openapi.yml
  format: yaml
  label: ProductClank Content API
  slug: productclank-com-content-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/productclank-com/openapi/productclank-com-content-api-openapi.yml
- filename: productclank-com-directory-api-openapi.yml
  format: yaml
  label: ProductClank Directory API
  slug: productclank-com-directory-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/productclank-com/openapi/productclank-com-directory-api-openapi.yml
- filename: productclank-com-payments-api-openapi.yml
  format: yaml
  label: ProductClank Payments API
  slug: productclank-com-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/productclank-com/openapi/productclank-com-payments-api-openapi.yml
- filename: productclank-com-social-api-openapi.yml
  format: yaml
  label: ProductClank Social API
  slug: productclank-com-social-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/productclank-com/openapi/productclank-com-social-api-openapi.yml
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
  domain: productclank.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - google
hosts:
- cert_expires: Feb 19 18:27:12 2027 GMT
  host: productclank.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 18 10:41:47 2027 GMT
  host: www.productclank.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: ProductClank Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for ProductClank, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: ProductClank
provider_slug: productclank-com
slug: productclank-com-domain-security
source_filename: productclank-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: productclank.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 19 18:27:12 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: www.productclank.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 18 10:41:47 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: productclank.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/productclank-com/security/productclank-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Growth
- Community
- Marketing
- Platform
---
