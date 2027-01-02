---
api_specs:
- filename: newsblur-authentication-api-openapi.yml
  format: yaml
  label: NewsBlur Authentication API
  slug: newsblur-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/newsblur/openapi/newsblur-authentication-api-openapi.yml
- filename: newsblur-classifiers-api-openapi.yml
  format: yaml
  label: NewsBlur Classifiers API
  slug: newsblur-classifiers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/newsblur/openapi/newsblur-classifiers-api-openapi.yml
- filename: newsblur-feed-management-api-openapi.yml
  format: yaml
  label: NewsBlur Feed Management API
  slug: newsblur-feed-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/newsblur/openapi/newsblur-feed-management-api-openapi.yml
- filename: newsblur-feeds-api-openapi.yml
  format: yaml
  label: NewsBlur Feeds API
  slug: newsblur-feeds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/newsblur/openapi/newsblur-feeds-api-openapi.yml
- filename: newsblur-import-export-api-openapi.yml
  format: yaml
  label: NewsBlur Import Export API
  slug: newsblur-import-export-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/newsblur/openapi/newsblur-import-export-api-openapi.yml
- filename: newsblur-social-api-openapi.yml
  format: yaml
  label: NewsBlur Social API
  slug: newsblur-social-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/newsblur/openapi/newsblur-social-api-openapi.yml
- filename: newsblur-stories-api-openapi.yml
  format: yaml
  label: NewsBlur Stories API
  slug: newsblur-stories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/newsblur/openapi/newsblur-stories-api-openapi.yml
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
  domain: newsblur.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 23 03:08:24 2027 GMT
  host: www.newsblur.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: NewsBlur Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for NewsBlur, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: NewsBlur
provider_slug: newsblur
slug: newsblur-domain-security
source_filename: newsblur-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.newsblur.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 23 03:08:24 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: newsblur.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/newsblur/security/newsblur-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Company
- RSS
- News
- Feed Reader
- Aggregator
- Social
- Content
- Media
- Open Source
- MCP
---
