---
api_specs:
- filename: sorted-travel-api-keys-api-openapi.yml
  format: yaml
  label: Sorted Travel Api Keys API
  slug: sorted-travel-api-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sorted-travel/openapi/sorted-travel-api-keys-api-openapi.yml
- filename: sorted-travel-batch-api-openapi.yml
  format: yaml
  label: Sorted Travel Batch API
  slug: sorted-travel-batch-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sorted-travel/openapi/sorted-travel-batch-api-openapi.yml
- filename: sorted-travel-destinations-api-openapi.yml
  format: yaml
  label: Sorted Travel Destinations API
  slug: sorted-travel-destinations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sorted-travel/openapi/sorted-travel-destinations-api-openapi.yml
- filename: sorted-travel-jobs-api-openapi.yml
  format: yaml
  label: Sorted Travel Jobs API
  slug: sorted-travel-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sorted-travel/openapi/sorted-travel-jobs-api-openapi.yml
- filename: sorted-travel-mcp-api-openapi.yml
  format: yaml
  label: Sorted Travel MCP API
  slug: sorted-travel-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sorted-travel/openapi/sorted-travel-mcp-api-openapi.yml
- filename: sorted-travel-sandbox-api-openapi.yml
  format: yaml
  label: Sorted Travel Sandbox API
  slug: sorted-travel-sandbox-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sorted-travel/openapi/sorted-travel-sandbox-api-openapi.yml
- filename: sorted-travel-status-api-openapi.yml
  format: yaml
  label: Sorted Travel Status API
  slug: sorted-travel-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sorted-travel/openapi/sorted-travel-status-api-openapi.yml
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-31'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: sorted.travel
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  8 12:57:43 2027 GMT
  host: sorted.travel
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h3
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
name: Sorted Travel Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Sorted Travel, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Sorted Travel
provider_slug: sorted-travel
slug: sorted-travel-domain-security
source_filename: sorted-travel-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-31'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: sorted.travel\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  8 12:57:43 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: sorted.travel\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-31'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/sorted-travel/security/sorted-travel-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Travel
- PersonalPlanner
- DestinationRanking
- Weather
- Visa
---
