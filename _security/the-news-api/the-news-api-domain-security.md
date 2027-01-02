---
api_specs:
- filename: the-news-api-all-news-api-openapi.yml
  format: yaml
  label: The News API All News API
  slug: the-news-api-all-news-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/the-news-api/openapi/the-news-api-all-news-api-openapi.yml
- filename: the-news-api-articles-api-openapi.yml
  format: yaml
  label: The News API Articles API
  slug: the-news-api-articles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/the-news-api/openapi/the-news-api-articles-api-openapi.yml
- filename: the-news-api-headlines-api-openapi.yml
  format: yaml
  label: The News API Headlines API
  slug: the-news-api-headlines-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/the-news-api/openapi/the-news-api-headlines-api-openapi.yml
- filename: the-news-api-similar-news-api-openapi.yml
  format: yaml
  label: The News API Similar News API
  slug: the-news-api-similar-news-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/the-news-api/openapi/the-news-api-similar-news-api-openapi.yml
- filename: the-news-api-sources-api-openapi.yml
  format: yaml
  label: The News API Sources API
  slug: the-news-api-sources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/the-news-api/openapi/the-news-api-sources-api-openapi.yml
- filename: the-news-api-top-stories-api-openapi.yml
  format: yaml
  label: The News API Top Stories API
  slug: the-news-api-top-stories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/the-news-api/openapi/the-news-api-top-stories-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: thenewsapi.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 22 21:27:06 2027 GMT
  host: www.thenewsapi.com
  hsts: false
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
- cert_expires: Feb 22 21:27:06 2027 GMT
  host: api.thenewsapi.com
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
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: The News API Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for The News API, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC absent.'
provider_name: The News API
provider_slug: the-news-api
slug: the-news-api-domain-security
source_filename: the-news-api-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.thenewsapi.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 22 21:27:06 2027 GMT\n  hsts: false\n- host: api.thenewsapi.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 22 21:27:06 2027 GMT\n  hsts: null\ndomains:\n- domain: thenewsapi.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/the-news-api/security/the-news-api-domain-security.yml
summary_line: TLSv1.3 · DNSSEC
tags:
- Articles
- Headlines
- News
- Media
- Search
- International
---
