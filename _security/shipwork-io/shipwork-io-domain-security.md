---
api_specs:
- filename: shipwork-io-audit-api-openapi.yml
  format: yaml
  label: shipwork-io Audit API
  slug: shipwork-io-audit-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shipwork-io/openapi/shipwork-io-audit-api-openapi.yml
- filename: shipwork-io-bulk-status-api-openapi.yml
  format: yaml
  label: shipwork-io Bulk Status API
  slug: shipwork-io-bulk-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shipwork-io/openapi/shipwork-io-bulk-status-api-openapi.yml
- filename: shipwork-io-check-api-openapi.yml
  format: yaml
  label: shipwork-io Check API
  slug: shipwork-io-check-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shipwork-io/openapi/shipwork-io-check-api-openapi.yml
- filename: shipwork-io-health-api-openapi.yml
  format: yaml
  label: shipwork-io Health API
  slug: shipwork-io-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shipwork-io/openapi/shipwork-io-health-api-openapi.yml
- filename: shipwork-io-score-api-openapi.yml
  format: yaml
  label: shipwork-io Score API
  slug: shipwork-io-score-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shipwork-io/openapi/shipwork-io-score-api-openapi.yml
- filename: shipwork-io-sitemap-generator-api-openapi.yml
  format: yaml
  label: shipwork-io Sitemap Generator API
  slug: shipwork-io-sitemap-generator-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shipwork-io/openapi/shipwork-io-sitemap-generator-api-openapi.yml
- filename: shipwork-io-stats-api-openapi.yml
  format: yaml
  label: shipwork-io Stats API
  slug: shipwork-io-stats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shipwork-io/openapi/shipwork-io-stats-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-11-24'
    published: false
  dnssec: false
  domain: shipwork.io
  spf: true
hosts:
- cert_expires: Feb 17 09:43:30 2027 GMT
  host: shipwork.io
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: shipwork-io Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for shipwork-io, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: shipwork-io
provider_slug: shipwork-io
slug: shipwork-io-domain-security
source_filename: shipwork-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: shipwork.io\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 17 09:43:30 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: shipwork.io\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-11-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/shipwork-io/security/shipwork-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
---
