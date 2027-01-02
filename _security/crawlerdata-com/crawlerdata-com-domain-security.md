---
api_specs:
- filename: crawlerdata-com-custom-search-compatible-api-openapi.yml
  format: yaml
  label: crawlerdata-com Custom Search-compatible API
  slug: crawlerdata-com-custom-search-compatible-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/crawlerdata-com/openapi/crawlerdata-com-custom-search-compatible-api-openapi.yml
- filename: crawlerdata-com-jobs-api-openapi.yml
  format: yaml
  label: crawlerdata-com Jobs API
  slug: crawlerdata-com-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/crawlerdata-com/openapi/crawlerdata-com-jobs-api-openapi.yml
- filename: crawlerdata-com-open-webui-api-openapi.yml
  format: yaml
  label: crawlerdata-com Open WebUI API
  slug: crawlerdata-com-open-webui-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/crawlerdata-com/openapi/crawlerdata-com-open-webui-api-openapi.yml
- filename: crawlerdata-com-serpapi-compatible-api-openapi.yml
  format: yaml
  label: crawlerdata-com Serp API Compatible API
  slug: crawlerdata-com-serpapi-compatible-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/crawlerdata-com/openapi/crawlerdata-com-serpapi-compatible-api-openapi.yml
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
  domain: crawlerdata.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 28 12:06:53 2027 GMT
  host: crawlerdata.com
  hsts: true
  hsts_max_age: 31556926
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  6 18:34:07 2027 GMT
  host: api.crawlerdata.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: crawlerdata-com Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for crawlerdata-com, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: crawlerdata-com
provider_slug: crawlerdata-com
slug: crawlerdata-com-domain-security
source_filename: crawlerdata-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: crawlerdata.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 28 12:06:53 2027 GMT\n  hsts: true\n  hsts_max_age: 31556926\n- host: api.crawlerdata.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  6 18:34:07 2027 GMT\n  hsts: null\ndomains:\n- domain: crawlerdata.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/crawlerdata-com/security/crawlerdata-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Search
- Google
- SERP
- Data
- E-Commerce
- SEO
---
