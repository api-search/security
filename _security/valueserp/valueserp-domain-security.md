---
api_specs:
- filename: valueserp-images-api-openapi.yml
  format: yaml
  label: ValueSERP Images API
  slug: valueserp-images-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/valueserp/openapi/valueserp-images-api-openapi.yml
- filename: valueserp-news-api-openapi.yml
  format: yaml
  label: ValueSERP News API
  slug: valueserp-news-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/valueserp/openapi/valueserp-news-api-openapi.yml
- filename: valueserp-places-api-openapi.yml
  format: yaml
  label: ValueSERP Places API
  slug: valueserp-places-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/valueserp/openapi/valueserp-places-api-openapi.yml
- filename: valueserp-product-api-openapi.yml
  format: yaml
  label: ValueSERP Product API
  slug: valueserp-product-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/valueserp/openapi/valueserp-product-api-openapi.yml
- filename: valueserp-search-api-openapi.yml
  format: yaml
  label: ValueSERP Search API
  slug: valueserp-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/valueserp/openapi/valueserp-search-api-openapi.yml
- filename: valueserp-shopping-api-openapi.yml
  format: yaml
  label: ValueSERP Shopping API
  slug: valueserp-shopping-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/valueserp/openapi/valueserp-shopping-api-openapi.yml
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
  domain: trajectdata.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - apple
  - google
  - microsoft
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: valueserp.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 26 19:00:46 2027 GMT
  host: trajectdata.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 22 22:23:35 2027 GMT
  host: api.valueserp.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: ValueSERP Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for ValueSERP, probed live across 2 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: ValueSERP
provider_slug: valueserp
slug: valueserp-domain-security
source_filename: valueserp-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: trajectdata.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 26 19:00:46 2027 GMT\n  hsts: false\n- host: api.valueserp.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 22 22:23:35 2027 GMT\n  hsts: null\ndomains:\n- domain: trajectdata.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - apple\n  - google\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: valueserp.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt:\
  \ false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/valueserp/security/valueserp-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- SERP
- Search Engine Results
- Google Search
- SEO
- Web Scraping
- Shopping Results
- News Search
- Image Search
- Local Search
- Places
- Data API
---
