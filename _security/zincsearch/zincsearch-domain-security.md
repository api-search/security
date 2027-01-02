---
api_specs:
- filename: zincsearch-document-api-openapi.yml
  format: yaml
  label: ZincSearch Document API
  slug: zincsearch-document-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zincsearch/openapi/zincsearch-document-api-openapi.yml
- filename: zincsearch-healthz-api-openapi.yml
  format: yaml
  label: ZincSearch Healthz API
  slug: zincsearch-healthz-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zincsearch/openapi/zincsearch-healthz-api-openapi.yml
- filename: zincsearch-index-api-openapi.yml
  format: yaml
  label: ZincSearch Index API
  slug: zincsearch-index-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zincsearch/openapi/zincsearch-index-api-openapi.yml
- filename: zincsearch-permission-api-openapi.yml
  format: yaml
  label: ZincSearch Permission API
  slug: zincsearch-permission-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zincsearch/openapi/zincsearch-permission-api-openapi.yml
- filename: zincsearch-role-api-openapi.yml
  format: yaml
  label: ZincSearch Role API
  slug: zincsearch-role-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zincsearch/openapi/zincsearch-role-api-openapi.yml
- filename: zincsearch-search-api-openapi.yml
  format: yaml
  label: ZincSearch Search API
  slug: zincsearch-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zincsearch/openapi/zincsearch-search-api-openapi.yml
- filename: zincsearch-user-api-openapi.yml
  format: yaml
  label: ZincSearch User API
  slug: zincsearch-user-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zincsearch/openapi/zincsearch-user-api-openapi.yml
- filename: zincsearch-version-api-openapi.yml
  format: yaml
  label: ZincSearch Version API
  slug: zincsearch-version-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zincsearch/openapi/zincsearch-version-api-openapi.yml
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
  domain: zincsearch.com
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: zinc.dev
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Jun 20 02:04:28 2027 GMT
  host: zincsearch.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Apr  4 23:59:59 2027 GMT
  host: zincsearch-docs.zinc.dev
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: ZincSearch Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for ZincSearch, probed live across 2 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: ZincSearch
provider_slug: zincsearch
slug: zincsearch-domain-security
source_filename: zincsearch-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: zincsearch.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 20 02:04:28 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: zincsearch-docs.zinc.dev\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr  4 23:59:59 2027 GMT\n  hsts: false\ndomains:\n- domain: zincsearch.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: zinc.dev\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n\
  \    published: false\n"
source_yaml_url: https://artifacts.apis.io/zincsearch/security/zincsearch-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Company
- Search
- Full-Text Search
- Open Source
- Self-Hosted
- Elasticsearch Compatible
---
