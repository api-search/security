---
api_specs:
- filename: lancedb-materializedview-api-openapi.yml
  format: yaml
  label: LanceDB MaterializedView API
  slug: lancedb-materializedview-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lancedb/openapi/lancedb-materializedview-api-openapi.yml
- filename: lancedb-namespace-api-openapi.yml
  format: yaml
  label: LanceDB Namespace API
  slug: lancedb-namespace-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lancedb/openapi/lancedb-namespace-api-openapi.yml
- filename: lancedb-table-api-openapi.yml
  format: yaml
  label: LanceDB Table API
  slug: lancedb-table-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lancedb/openapi/lancedb-table-api-openapi.yml
- filename: lancedb-transaction-api-openapi.yml
  format: yaml
  label: LanceDB Transaction API
  slug: lancedb-transaction-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lancedb/openapi/lancedb-transaction-api-openapi.yml
- filename: lancedb-data-api-openapi.yml
  format: yaml
  label: LanceDB Data API
  slug: lancedb-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lancedb/openapi/lancedb-data-api-openapi.yml
- filename: lancedb-tables-api-openapi.yml
  format: yaml
  label: LanceDB Tables API
  slug: lancedb-tables-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lancedb/openapi/lancedb-tables-api-openapi.yml
description: ''
domains:
- caa:
  - 0 issuewild "awstrust.com"
  - 0 issue "amazon.com"
  - 0 issue "amazonaws.com"
  - 0 issue "amazontrust.com"
  - 0 issue "awstrust.com"
  - 0 issue "letsencrypt.org"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-10'
    published: false
  dnssec: false
  domain: lancedb.com
  spf: true
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-10'
    published: false
  dnssec: true
  domain: lance.org
  spf: true
hosts:
- cert_expires: Feb 23 16:11:05 2027 GMT
  host: lancedb.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
- cert_expires: Feb  6 13:41:51 2027 GMT
  host: lance.org
  hsts: false
  https: true
  tls_version: TLSv1.3
- cert_expires: Jan 29 04:33:07 2027 GMT
  host: pypi.org
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: LanceDB Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for LanceDB, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: LanceDB
provider_slug: lancedb
slug: lancedb-domain-security
source_filename: lancedb-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-10'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: lancedb.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 23 16:11:05 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: lance.org\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  6 13:41:51 2027 GMT\n  hsts: false\n- host: pypi.org\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 29 04:33:07 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: lancedb.com\n  dnssec: false\n  caa:\n  - 0 issuewild \"awstrust.com\"\n  - 0 issue \"amazon.com\"\n  - 0 issue \"amazonaws.com\"\n  - 0 issue \"amazontrust.com\"\n  - 0 issue \"awstrust.com\"\n  - 0 issue \"letsencrypt.org\"\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-10'\n    published: false\n- domain: lance.org\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n\
  \    checked: '2026-12-10'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/lancedb/security/lancedb-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Vector Search
- Multi-Modal
- Lance Format
- Lakehouse
- RAG
- Agent Memory
- Open Source
- Embeddings
- Full-Text Search
- Hybrid Search
- Columnar Storage
- Arrow
- AI Infrastructure
---
