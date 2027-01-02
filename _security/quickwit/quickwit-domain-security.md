---
api_specs:
- filename: quickwit-cluster-api-openapi.yml
  format: yaml
  label: Quickwit Cluster API
  slug: quickwit-cluster-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quickwit/openapi/quickwit-cluster-api-openapi.yml
- filename: quickwit-delete-tasks-api-openapi.yml
  format: yaml
  label: Quickwit Delete Tasks API
  slug: quickwit-delete-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quickwit/openapi/quickwit-delete-tasks-api-openapi.yml
- filename: quickwit-index-templates-api-openapi.yml
  format: yaml
  label: Quickwit Index Templates API
  slug: quickwit-index-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quickwit/openapi/quickwit-index-templates-api-openapi.yml
- filename: quickwit-indexes-api-openapi.yml
  format: yaml
  label: Quickwit Indexes API
  slug: quickwit-indexes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quickwit/openapi/quickwit-indexes-api-openapi.yml
- filename: quickwit-ingest-api-openapi.yml
  format: yaml
  label: Quickwit Ingest API
  slug: quickwit-ingest-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quickwit/openapi/quickwit-ingest-api-openapi.yml
- filename: quickwit-search-api-openapi.yml
  format: yaml
  label: Quickwit Search API
  slug: quickwit-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quickwit/openapi/quickwit-search-api-openapi.yml
- filename: quickwit-sources-api-openapi.yml
  format: yaml
  label: Quickwit Sources API
  slug: quickwit-sources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quickwit/openapi/quickwit-sources-api-openapi.yml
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
  domain: quickwit.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar 17 02:38:51 2027 GMT
  host: quickwit.io
  hsts: true
  hsts_max_age: 31556952
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Quickwit Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Quickwit, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: Quickwit
provider_slug: quickwit
slug: quickwit-domain-security
source_filename: quickwit-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: quickwit.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 17 02:38:51 2027 GMT\n  hsts: true\n  hsts_max_age: 31556952\ndomains:\n- domain: quickwit.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/quickwit/security/quickwit-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Search
- Log Management
- Observability
- Full-Text Search
- Cloud-Native
- Open Source
- Distributed Tracing
- Analytics
---
