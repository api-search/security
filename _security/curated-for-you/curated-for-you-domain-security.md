---
api_specs:
- filename: curated-for-you-companies-api-openapi.yml
  format: yaml
  label: Curated for You Companies API
  slug: curated-for-you-companies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/curated-for-you/openapi/curated-for-you-companies-api-openapi.yml
- filename: curated-for-you-curations-api-openapi.yml
  format: yaml
  label: Curated for You Curations API
  slug: curated-for-you-curations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/curated-for-you/openapi/curated-for-you-curations-api-openapi.yml
- filename: curated-for-you-users-api-openapi.yml
  format: yaml
  label: Curated for You Users API
  slug: curated-for-you-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/curated-for-you/openapi/curated-for-you-users-api-openapi.yml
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
  domain: curatedforyou.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - zendesk
hosts:
- cert_expires: Feb  4 23:08:46 2027 GMT
  host: curatedforyou.io
  hsts: true
  hsts_max_age: 15552000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 23 03:16:14 2027 GMT
  host: api.curatedforyou.io
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Curated for You Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Curated for You, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: Curated for You
provider_slug: curated-for-you
slug: curated-for-you-domain-security
source_filename: curated-for-you-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: curatedforyou.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  4 23:08:46 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\n- host: api.curatedforyou.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 23 03:16:14 2027 GMT\n  hsts: null\ndomains:\n- domain: curatedforyou.io\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - zendesk\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/curated-for-you/security/curated-for-you-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- E-Commerce
- Retail
- Product Discovery
- Personalization
- Artificial Intelligence
- Curation
- Shopify
- Lifestyle Commerce
---
