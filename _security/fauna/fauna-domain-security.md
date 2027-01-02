---
api_specs:
- filename: fauna-event-streaming-asyncapi.yml
  format: yaml
  label: Fauna Event Streaming API
  slug: event-streaming-api
  spec_type: AsyncAPI
  url: https://artifacts.apis.io/fauna/asyncapi/fauna-event-streaming-asyncapi.yml
- filename: fauna-eventfeeds-api-openapi.yml
  format: yaml
  label: fauna EventFeeds API
  slug: fauna-eventfeeds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fauna/openapi/fauna-eventfeeds-api-openapi.yml
- filename: fauna-query-api-openapi.yml
  format: yaml
  label: fauna Query API
  slug: fauna-query-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fauna/openapi/fauna-query-api-openapi.yml
- filename: fauna-schema-api-openapi.yml
  format: yaml
  label: fauna Schema API
  slug: fauna-schema-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fauna/openapi/fauna-schema-api-openapi.yml
- filename: fauna-graph-ql-api-openapi.yml
  format: yaml
  label: Fauna Graph QL API
  slug: fauna-graph-ql-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fauna/openapi/fauna-graph-ql-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: fauna.com
  mta_sts: false
  mx: 0
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications: []
hosts:
- host: docs.fauna.com
  https: false
  https_record:
    present: false
- host: db.fauna.com
  https: false
  https_record:
    present: false
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Fauna Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Fauna, probed live across 2 host(s) and 1 registrable domain(s). Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Fauna
provider_slug: fauna
slug: fauna-domain-security
source_filename: fauna-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: docs.fauna.com\n  https_record:\n    present: false\n  https: false\n- host: db.fauna.com\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: fauna.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/fauna/security/fauna-domain-security.yml
summary_line: DMARC
tags:
- Database
- Document Database
- Serverless
- Distributed Systems
- Change Data Capture
- GraphQL
- Cloud
- Developer Tools
- Defunct
---
