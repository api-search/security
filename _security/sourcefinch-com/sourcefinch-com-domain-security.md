---
api_specs:
- filename: sourcefinch-com-catalog-api-openapi.yml
  format: yaml
  label: SourceFinch Catalog API
  slug: sourcefinch-com-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sourcefinch-com/openapi/sourcefinch-com-catalog-api-openapi.yml
- filename: sourcefinch-com-delivery-api-openapi.yml
  format: yaml
  label: SourceFinch Delivery API
  slug: sourcefinch-com-delivery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sourcefinch-com/openapi/sourcefinch-com-delivery-api-openapi.yml
- filename: sourcefinch-com-evidence-api-openapi.yml
  format: yaml
  label: SourceFinch Evidence API
  slug: sourcefinch-com-evidence-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sourcefinch-com/openapi/sourcefinch-com-evidence-api-openapi.yml
- filename: sourcefinch-com-meta-api-openapi.yml
  format: yaml
  label: SourceFinch Meta API
  slug: sourcefinch-com-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sourcefinch-com/openapi/sourcefinch-com-meta-api-openapi.yml
- filename: sourcefinch-com-records-api-openapi.yml
  format: yaml
  label: SourceFinch Records API
  slug: sourcefinch-com-records-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sourcefinch-com/openapi/sourcefinch-com-records-api-openapi.yml
- filename: sourcefinch-com-runs-api-openapi.yml
  format: yaml
  label: SourceFinch Runs API
  slug: sourcefinch-com-runs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sourcefinch-com/openapi/sourcefinch-com-runs-api-openapi.yml
- filename: sourcefinch-com-sources-api-openapi.yml
  format: yaml
  label: SourceFinch Sources API
  slug: sourcefinch-com-sources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sourcefinch-com/openapi/sourcefinch-com-sources-api-openapi.yml
- filename: sourcefinch-com-workspace-api-openapi.yml
  format: yaml
  label: SourceFinch Workspace API
  slug: sourcefinch-com-workspace-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sourcefinch-com/openapi/sourcefinch-com-workspace-api-openapi.yml
description: ''
domains:
- caa:
  - 0 issue "sectigo.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-25'
    published: false
  dnssec: false
  domain: sourcefinch.com
  spf: true
hosts:
- cert_expires: Jan 18 12:56:22 2027 GMT
  host: sourcefinch.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: SourceFinch Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for SourceFinch, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: SourceFinch
provider_slug: sourcefinch-com
slug: sourcefinch-com-domain-security
source_filename: sourcefinch-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-25'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: sourcefinch.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 18 12:56:22 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: sourcefinch.com\n  dnssec: false\n  caa:\n  - 0 issue \"sectigo.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-25'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/sourcefinch-com/security/sourcefinch-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Data
- Monitoring
- Automation
- Company
---
