---
api_specs:
- filename: hjarni-com-containers-api-openapi.yml
  format: yaml
  label: Hjarni Containers API
  slug: hjarni-com-containers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hjarni-com/openapi/hjarni-com-containers-api-openapi.yml
- filename: hjarni-com-dashboard-api-openapi.yml
  format: yaml
  label: Hjarni Dashboard API
  slug: hjarni-com-dashboard-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hjarni-com/openapi/hjarni-com-dashboard-api-openapi.yml
- filename: hjarni-com-files-api-openapi.yml
  format: yaml
  label: Hjarni Files API
  slug: hjarni-com-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hjarni-com/openapi/hjarni-com-files-api-openapi.yml
- filename: hjarni-com-me-api-openapi.yml
  format: yaml
  label: Hjarni Me API
  slug: hjarni-com-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hjarni-com/openapi/hjarni-com-me-api-openapi.yml
- filename: hjarni-com-notes-api-openapi.yml
  format: yaml
  label: Hjarni Notes API
  slug: hjarni-com-notes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hjarni-com/openapi/hjarni-com-notes-api-openapi.yml
- filename: hjarni-com-search-api-openapi.yml
  format: yaml
  label: Hjarni Search API
  slug: hjarni-com-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hjarni-com/openapi/hjarni-com-search-api-openapi.yml
- filename: hjarni-com-tags-api-openapi.yml
  format: yaml
  label: Hjarni Tags API
  slug: hjarni-com-tags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hjarni-com/openapi/hjarni-com-tags-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: hjarni.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ?all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 13 04:34:55 2027 GMT
  host: hjarni.com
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
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Hjarni Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Hjarni, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Hjarni
provider_slug: hjarni-com
slug: hjarni-com-domain-security
source_filename: hjarni-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: hjarni.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 13 04:34:55 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\ndomains:\n- domain: hjarni.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ?all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/hjarni-com/security/hjarni-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Artificial Intelligence
- Memory
- Knowledge Base
- Integration
---
