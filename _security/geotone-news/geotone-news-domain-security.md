---
api_specs:
- filename: geotone-news-briefings-api-openapi.yml
  format: yaml
  label: Geotone Briefings API
  slug: geotone-news-briefings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/geotone-news/openapi/geotone-news-briefings-api-openapi.yml
- filename: geotone-news-countries-api-openapi.yml
  format: yaml
  label: Geotone Countries API
  slug: geotone-news-countries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/geotone-news/openapi/geotone-news-countries-api-openapi.yml
- filename: geotone-news-outbreaks-api-openapi.yml
  format: yaml
  label: Geotone Outbreaks API
  slug: geotone-news-outbreaks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/geotone-news/openapi/geotone-news-outbreaks-api-openapi.yml
- filename: geotone-news-relations-api-openapi.yml
  format: yaml
  label: Geotone Relations API
  slug: geotone-news-relations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/geotone-news/openapi/geotone-news-relations-api-openapi.yml
- filename: geotone-news-topics-api-openapi.yml
  format: yaml
  label: Geotone Topics API
  slug: geotone-news-topics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/geotone-news/openapi/geotone-news-topics-api-openapi.yml
- filename: geotone-news-trending-api-openapi.yml
  format: yaml
  label: Geotone Trending API
  slug: geotone-news-trending-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/geotone-news/openapi/geotone-news-trending-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: geotone.news
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 26 22:28:24 2027 GMT
  host: geotone.news
  hsts: null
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
name: Geotone Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Geotone, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Geotone
provider_slug: geotone-news
slug: geotone-news-domain-security
source_filename: geotone-news-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: geotone.news\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 26 22:28:24 2027 GMT\n  hsts: null\ndomains:\n- domain: geotone.news\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/geotone-news/security/geotone-news-domain-security.yml
summary_line: TLSv1.3
tags:
- Company
- News
- Media Analytics
- Geopolitics
- Data
---
