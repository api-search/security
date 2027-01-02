---
api_specs:
- filename: 99designs-briefs-api-openapi.yml
  format: yaml
  label: 99designs Briefs API
  slug: 99designs-briefs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/99designs/openapi/99designs-briefs-api-openapi.yml
- filename: 99designs-coupons-api-openapi.yml
  format: yaml
  label: 99designs Coupons API
  slug: 99designs-coupons-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/99designs/openapi/99designs-coupons-api-openapi.yml
- filename: 99designs-designers-api-openapi.yml
  format: yaml
  label: 99designs Designers API
  slug: 99designs-designers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/99designs/openapi/99designs-designers-api-openapi.yml
- filename: 99designs-products-api-openapi.yml
  format: yaml
  label: 99designs Products API
  slug: 99designs-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/99designs/openapi/99designs-products-api-openapi.yml
- filename: 99designs-orders-api-openapi.yml
  format: yaml
  label: 99designs Orders API
  slug: 99designs-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/99designs/openapi/99designs-orders-api-openapi.yml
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
  domain: 99designs.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - atlassian
  - google
  - microsoft
hosts:
- cert_expires: Mar 25 23:59:59 2027 GMT
  host: www.99designs.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  1 23:59:59 2027 GMT
  host: api.99designs.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: 99designs Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for 99designs, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: 99designs
provider_slug: 99designs
slug: 99designs-domain-security
source_filename: 99designs-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.99designs.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 25 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.99designs.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Feb  1 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: 99designs.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - atlassian\n  - google\n  - microsoft\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/99designs/security/99designs-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Media
- Design
- Marketplace
- Creative
- Freelance
- Graphic Design
- Branding
---
