---
api_specs:
- filename: newsapi-everything-api-openapi.yml
  format: yaml
  label: NewsAPI Everything API
  slug: newsapi-everything-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/newsapi/openapi/newsapi-everything-api-openapi.yml
- filename: newsapi-sources-api-openapi.yml
  format: yaml
  label: NewsAPI Sources API
  slug: newsapi-sources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/newsapi/openapi/newsapi-sources-api-openapi.yml
- filename: newsapi-top-headlines-api-openapi.yml
  format: yaml
  label: NewsAPI Top Headlines API
  slug: newsapi-top-headlines-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/newsapi/openapi/newsapi-top-headlines-api-openapi.yml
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
  domain: newsapi.org
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ?all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 10 02:10:10 2027 GMT
  host: newsapi.org
  hsts: false
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: NewsAPI Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for NewsAPI, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: NewsAPI
provider_slug: newsapi
slug: newsapi-domain-security
source_filename: newsapi-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: newsapi.org\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 10 02:10:10 2027 GMT\n  hsts: false\ndomains:\n- domain: newsapi.org\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ?all\n  txt_verifications: []\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/newsapi/security/newsapi-domain-security.yml
summary_line: TLSv1.3
tags:
- News
- Headlines
- Articles
- Search
- Media
- Content
- REST
- JSON
---
