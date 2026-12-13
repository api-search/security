---
api_specs:
- filename: orbisearch-com-public-api-v1-api-openapi.yml
  format: yaml
  label: OrbiSearch Public API v1 API
  slug: orbisearch-com-public-api-v1-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/orbisearch-com/openapi/orbisearch-com-public-api-v1-api-openapi.yml
- filename: orbisearch-com-unlimited-plans-api-openapi.yml
  format: yaml
  label: OrbiSearch Unlimited Plans API
  slug: orbisearch-com-unlimited-plans-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/orbisearch-com/openapi/orbisearch-com-unlimited-plans-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-11-22'
    published: false
  dnssec: false
  domain: orbisearch.com
  spf: true
hosts:
- cert_expires: Jan 28 07:25:55 2027 GMT
  host: orbisearch.com
  hsts: true
  hsts_max_age: 15552000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: OrbiSearch Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for OrbiSearch, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: OrbiSearch
provider_slug: orbisearch-com
slug: orbisearch-com-domain-security
source_filename: orbisearch-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-22'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: orbisearch.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 28 07:25:55 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\ndomains:\n- domain: orbisearch.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-11-22'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/orbisearch-com/security/orbisearch-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Email Verification
- Email Enrichment
- B2B Data
- Data Platforms
---
