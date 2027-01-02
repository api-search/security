---
api_specs:
- filename: dap-solutions-change-api-openapi.yml
  format: yaml
  label: Dartmouth Advisory Partners Change API
  slug: dap-solutions-change-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dap-solutions/openapi/dap-solutions-change-api-openapi.yml
- filename: dap-solutions-compute-api-openapi.yml
  format: yaml
  label: Dartmouth Advisory Partners Compute API
  slug: dap-solutions-compute-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dap-solutions/openapi/dap-solutions-compute-api-openapi.yml
- filename: dap-solutions-compute-day-count-to-settlement-api-openapi.yml
  format: yaml
  label: Dartmouth Advisory Partners Compute Day Count To Settlement API
  slug: dap-solutions-compute-day-count-to-settlement-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dap-solutions/openapi/dap-solutions-compute-day-count-to-settlement-api-openapi.yml
- filename: dap-solutions-convert-unix-timestamp-to-date-api-openapi.yml
  format: yaml
  label: Dartmouth Advisory Partners Convert Unix Timestamp To Date API
  slug: dap-solutions-convert-unix-timestamp-to-date-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dap-solutions/openapi/dap-solutions-convert-unix-timestamp-to-date-api-openapi.yml
- filename: dap-solutions-coverage-api-openapi.yml
  format: yaml
  label: Dartmouth Advisory Partners Coverage API
  slug: dap-solutions-coverage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dap-solutions/openapi/dap-solutions-coverage-api-openapi.yml
- filename: dap-solutions-decode-base64-to-text-api-openapi.yml
  format: yaml
  label: Dartmouth Advisory Partners Decode Base64 To Text API
  slug: dap-solutions-decode-base64-to-text-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dap-solutions/openapi/dap-solutions-decode-base64-to-text-api-openapi.yml
- filename: dap-solutions-diff-two-line-lists-api-openapi.yml
  format: yaml
  label: Dartmouth Advisory Partners Diff Two Line Lists API
  slug: dap-solutions-diff-two-line-lists-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dap-solutions/openapi/dap-solutions-diff-two-line-lists-api-openapi.yml
- filename: dap-solutions-recent-api-openapi.yml
  format: yaml
  label: Dartmouth Advisory Partners Recent API
  slug: dap-solutions-recent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dap-solutions/openapi/dap-solutions-recent-api-openapi.yml
- filename: dap-solutions-search-api-openapi.yml
  format: yaml
  label: Dartmouth Advisory Partners Search API
  slug: dap-solutions-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dap-solutions/openapi/dap-solutions-search-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: dap.solutions
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 18 04:38:03 2027 GMT
  host: dap.solutions
  hsts: true
  hsts_max_age: 15552000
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
- cert_expires: Feb 18 04:38:03 2027 GMT
  host: bellwether.dap.solutions
  hsts: true
  hsts_max_age: 15552000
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
- cert_expires: Feb  1 21:08:08 2027 GMT
  host: foundry.dap.solutions
  hsts: true
  hsts_max_age: 15552000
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
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Dartmouth Advisory Partners Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Dartmouth Advisory Partners, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Dartmouth Advisory Partners
provider_slug: dap-solutions
slug: dap-solutions-domain-security
source_filename: dap-solutions-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: dap.solutions\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 18 04:38:03 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\n- host: bellwether.dap.solutions\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 18 04:38:03 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\n- host: foundry.dap.solutions\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  1 21:08:08 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\ndomains:\n- domain: dap.solutions\n  dnssec: true\n  dnssec_validated: true\n  caa:\
  \ []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/dap-solutions/security/dap-solutions-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Governance
- Artificial Intelligence
- Toronto
- Institutional
- Technology
- Company
---
