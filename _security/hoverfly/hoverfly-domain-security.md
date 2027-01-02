---
api_specs:
- filename: hoverfly-cache-api-openapi.yml
  format: yaml
  label: Hoverfly Cache API
  slug: hoverfly-cache-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hoverfly/openapi/hoverfly-cache-api-openapi.yml
- filename: hoverfly-diff-api-openapi.yml
  format: yaml
  label: Hoverfly Diff API
  slug: hoverfly-diff-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hoverfly/openapi/hoverfly-diff-api-openapi.yml
- filename: hoverfly-hoverfly-api-openapi.yml
  format: yaml
  label: Hoverfly API
  slug: hoverfly-hoverfly-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hoverfly/openapi/hoverfly-hoverfly-api-openapi.yml
- filename: hoverfly-journal-api-openapi.yml
  format: yaml
  label: Hoverfly Journal API
  slug: hoverfly-journal-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hoverfly/openapi/hoverfly-journal-api-openapi.yml
- filename: hoverfly-logs-api-openapi.yml
  format: yaml
  label: Hoverfly Logs API
  slug: hoverfly-logs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hoverfly/openapi/hoverfly-logs-api-openapi.yml
- filename: hoverfly-post-serve-actions-api-openapi.yml
  format: yaml
  label: Hoverfly Post-Serve Actions API
  slug: hoverfly-post-serve-actions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hoverfly/openapi/hoverfly-post-serve-actions-api-openapi.yml
- filename: hoverfly-simulation-api-openapi.yml
  format: yaml
  label: Hoverfly Simulation API
  slug: hoverfly-simulation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hoverfly/openapi/hoverfly-simulation-api-openapi.yml
- filename: hoverfly-state-api-openapi.yml
  format: yaml
  label: Hoverfly State API
  slug: hoverfly-state-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hoverfly/openapi/hoverfly-state-api-openapi.yml
- filename: hoverfly-system-api-openapi.yml
  format: yaml
  label: Hoverfly System API
  slug: hoverfly-system-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hoverfly/openapi/hoverfly-system-api-openapi.yml
- filename: hoverfly-templating-data-api-openapi.yml
  format: yaml
  label: Hoverfly Templating Data API
  slug: hoverfly-templating-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hoverfly/openapi/hoverfly-templating-data-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: hoverfly.io
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
hosts:
- cert_expires: Feb 18 13:38:35 2027 GMT
  host: hoverfly.io
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 28 12:52:58 2027 GMT
  host: docs.hoverfly.io
  hsts: false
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
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Hoverfly Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Hoverfly, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: Hoverfly
provider_slug: hoverfly
slug: hoverfly-domain-security
source_filename: hoverfly-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: hoverfly.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 18 13:38:35 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.hoverfly.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 28 12:52:58 2027 GMT\n  hsts: false\ndomains:\n- domain: hoverfly.io\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/hoverfly/security/hoverfly-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Mocking
- Testing
---
