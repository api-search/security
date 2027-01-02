---
api_specs:
- filename: milvus-collections-api-openapi.yml
  format: yaml
  label: Milvus Collections API
  slug: milvus-collections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/milvus/openapi/milvus-collections-api-openapi.yml
- filename: milvus-entities-api-openapi.yml
  format: yaml
  label: Milvus Entities API
  slug: milvus-entities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/milvus/openapi/milvus-entities-api-openapi.yml
- filename: milvus-indexes-api-openapi.yml
  format: yaml
  label: Milvus Indexes API
  slug: milvus-indexes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/milvus/openapi/milvus-indexes-api-openapi.yml
- filename: milvus-partitions-api-openapi.yml
  format: yaml
  label: Milvus Partitions API
  slug: milvus-partitions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/milvus/openapi/milvus-partitions-api-openapi.yml
- filename: milvus-roles-api-openapi.yml
  format: yaml
  label: Milvus Roles API
  slug: milvus-roles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/milvus/openapi/milvus-roles-api-openapi.yml
- filename: milvus-users-api-openapi.yml
  format: yaml
  label: Milvus Users API
  slug: milvus-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/milvus/openapi/milvus-users-api-openapi.yml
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
  domain: milvus.io
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jun  8 00:41:38 2027 GMT
  host: milvus.io
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Milvus Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Milvus, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Milvus
provider_slug: milvus
slug: milvus-domain-security
source_filename: milvus-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: milvus.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun  8 00:41:38 2027 GMT\n  hsts: false\ndomains:\n- domain: milvus.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/milvus/security/milvus-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Vector Search
- Artificial Intelligence
- Embeddings
- Open Source
- Cloud-Native
- Database
---
