---
api_specs:
- filename: fetchlayer-airbnb-api-openapi.yml
  format: yaml
  label: HootCodes Airbnb API
  slug: fetchlayer-airbnb-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fetchlayer/openapi/fetchlayer-airbnb-api-openapi.yml
- filename: fetchlayer-bing-api-openapi.yml
  format: yaml
  label: HootCodes Bing API
  slug: fetchlayer-bing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fetchlayer/openapi/fetchlayer-bing-api-openapi.yml
- filename: fetchlayer-douyin-api-openapi.yml
  format: yaml
  label: HootCodes Douyin API
  slug: fetchlayer-douyin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fetchlayer/openapi/fetchlayer-douyin-api-openapi.yml
- filename: fetchlayer-duckduckgo-api-openapi.yml
  format: yaml
  label: HootCodes Duckduckgo API
  slug: fetchlayer-duckduckgo-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fetchlayer/openapi/fetchlayer-duckduckgo-api-openapi.yml
- filename: fetchlayer-ebay-api-openapi.yml
  format: yaml
  label: HootCodes eBay API
  slug: fetchlayer-ebay-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fetchlayer/openapi/fetchlayer-ebay-api-openapi.yml
- filename: fetchlayer-temu-api-openapi.yml
  format: yaml
  label: HootCodes Temu API
  slug: fetchlayer-temu-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fetchlayer/openapi/fetchlayer-temu-api-openapi.yml
- filename: fetchlayer-weibo-api-openapi.yml
  format: yaml
  label: HootCodes Weibo API
  slug: fetchlayer-weibo-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fetchlayer/openapi/fetchlayer-weibo-api-openapi.yml
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: fetchlayer.dev
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  5 22:14:46 2027 GMT
  host: fetchlayer.dev
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 20 16:27:22 2027 GMT
  host: api.fetchlayer.dev
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: HootCodes Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for HootCodes, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: HootCodes
provider_slug: fetchlayer
slug: fetchlayer-domain-security
source_filename: fetchlayer-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: fetchlayer.dev\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  5 22:14:46 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.fetchlayer.dev\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 20 16:27:22 2027 GMT\n  hsts: null\ndomains:\n- domain: fetchlayer.dev\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/fetchlayer/security/fetchlayer-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Social Media
- Data Extraction
- Software-as-a-Service
---
