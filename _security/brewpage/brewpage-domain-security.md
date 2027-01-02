---
api_specs:
- filename: brewpage-files-api-openapi.yml
  format: yaml
  label: BrewPage Files API
  slug: brewpage-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/brewpage/openapi/brewpage-files-api-openapi.yml
- filename: brewpage-gallery-api-openapi.yml
  format: yaml
  label: BrewPage Gallery API
  slug: brewpage-gallery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/brewpage/openapi/brewpage-gallery-api-openapi.yml
- filename: brewpage-html-api-openapi.yml
  format: yaml
  label: BrewPage HTML API
  slug: brewpage-html-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/brewpage/openapi/brewpage-html-api-openapi.yml
- filename: brewpage-json-api-openapi.yml
  format: yaml
  label: BrewPage JSON API
  slug: brewpage-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/brewpage/openapi/brewpage-json-api-openapi.yml
- filename: brewpage-kv-api-openapi.yml
  format: yaml
  label: BrewPage KV API
  slug: brewpage-kv-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/brewpage/openapi/brewpage-kv-api-openapi.yml
- filename: brewpage-namespace-api-openapi.yml
  format: yaml
  label: BrewPage Namespace API
  slug: brewpage-namespace-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/brewpage/openapi/brewpage-namespace-api-openapi.yml
- filename: brewpage-owner-check-api-openapi.yml
  format: yaml
  label: BrewPage Owner Check API
  slug: brewpage-owner-check-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/brewpage/openapi/brewpage-owner-check-api-openapi.yml
- filename: brewpage-preview-api-openapi.yml
  format: yaml
  label: BrewPage Preview API
  slug: brewpage-preview-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/brewpage/openapi/brewpage-preview-api-openapi.yml
- filename: brewpage-reports-api-openapi.yml
  format: yaml
  label: BrewPage Reports API
  slug: brewpage-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/brewpage/openapi/brewpage-reports-api-openapi.yml
- filename: brewpage-seo-api-openapi.yml
  format: yaml
  label: BrewPage SEO API
  slug: brewpage-seo-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/brewpage/openapi/brewpage-seo-api-openapi.yml
- filename: brewpage-short-links-api-openapi.yml
  format: yaml
  label: BrewPage Short Links API
  slug: brewpage-short-links-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/brewpage/openapi/brewpage-short-links-api-openapi.yml
- filename: brewpage-sites-api-openapi.yml
  format: yaml
  label: BrewPage Sites API
  slug: brewpage-sites-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/brewpage/openapi/brewpage-sites-api-openapi.yml
- filename: brewpage-stats-api-openapi.yml
  format: yaml
  label: BrewPage Stats API
  slug: brewpage-stats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/brewpage/openapi/brewpage-stats-api-openapi.yml
- filename: brewpage-hosting-management-api-openapi.yml
  format: yaml
  label: BrewPage Hosting Management API
  slug: brewpage-hosting-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/brewpage/openapi/brewpage-hosting-management-api-openapi.yml
- filename: brewpage-owner-token-api-openapi.yml
  format: yaml
  label: BrewPage Owner Token API
  slug: brewpage-owner-token-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/brewpage/openapi/brewpage-owner-token-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: brewpage.app
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  4 23:35:57 2027 GMT
  host: www.brewpage.app
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  4 22:17:30 2027 GMT
  host: brewpage.app
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: BrewPage Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for BrewPage, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: BrewPage
provider_slug: brewpage
slug: brewpage-domain-security
source_filename: brewpage-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.brewpage.app\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  4 23:35:57 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: brewpage.app\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  4 22:17:30 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: brewpage.app\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/brewpage/security/brewpage-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Hosting
- Markdown
- HTML
- AI Artifacts
- File Hosting
- Developer Tools
---
