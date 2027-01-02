---
api_specs:
- filename: amazon-memorydb-clusters-api-openapi.yml
  format: yaml
  label: Amazon MemoryDB Clusters API
  slug: amazon-memorydb-clusters-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-memorydb/openapi/amazon-memorydb-clusters-api-openapi.yml
- filename: amazon-memorydb-events-api-openapi.yml
  format: yaml
  label: Amazon MemoryDB Events API
  slug: amazon-memorydb-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-memorydb/openapi/amazon-memorydb-events-api-openapi.yml
- filename: amazon-memorydb-nodetypes-api-openapi.yml
  format: yaml
  label: Amazon MemoryDB NodeTypes API
  slug: amazon-memorydb-nodetypes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-memorydb/openapi/amazon-memorydb-nodetypes-api-openapi.yml
- filename: amazon-memorydb-reservednodes-api-openapi.yml
  format: yaml
  label: Amazon MemoryDB ReservedNodes API
  slug: amazon-memorydb-reservednodes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-memorydb/openapi/amazon-memorydb-reservednodes-api-openapi.yml
- filename: amazon-memorydb-shards-api-openapi.yml
  format: yaml
  label: Amazon MemoryDB Shards API
  slug: amazon-memorydb-shards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-memorydb/openapi/amazon-memorydb-shards-api-openapi.yml
- filename: amazon-memorydb-snapshots-api-openapi.yml
  format: yaml
  label: Amazon MemoryDB Snapshots API
  slug: amazon-memorydb-snapshots-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-memorydb/openapi/amazon-memorydb-snapshots-api-openapi.yml
- filename: amazon-memorydb-tags-api-openapi.yml
  format: yaml
  label: Amazon MemoryDB Tags API
  slug: amazon-memorydb-tags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-memorydb/openapi/amazon-memorydb-tags-api-openapi.yml
- filename: amazon-memorydb-users-api-openapi.yml
  format: yaml
  label: Amazon MemoryDB Users API
  slug: amazon-memorydb-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-memorydb/openapi/amazon-memorydb-users-api-openapi.yml
- filename: amazon-memorydb-acls-api-openapi.yml
  format: yaml
  label: Amazon MemoryDB AC Ls API
  slug: amazon-memorydb-acls-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-memorydb/openapi/amazon-memorydb-acls-api-openapi.yml
- filename: amazon-memorydb-engine-versions-api-openapi.yml
  format: yaml
  label: Amazon MemoryDB Engine Versions API
  slug: amazon-memorydb-engine-versions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-memorydb/openapi/amazon-memorydb-engine-versions-api-openapi.yml
- filename: amazon-memorydb-parameter-groups-api-openapi.yml
  format: yaml
  label: Amazon MemoryDB Parameter Groups API
  slug: amazon-memorydb-parameter-groups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-memorydb/openapi/amazon-memorydb-parameter-groups-api-openapi.yml
- filename: amazon-memorydb-subnet-groups-api-openapi.yml
  format: yaml
  label: Amazon MemoryDB Subnet Groups API
  slug: amazon-memorydb-subnet-groups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-memorydb/openapi/amazon-memorydb-subnet-groups-api-openapi.yml
- filename: amazon-memorydb-multi-region-cluster-api-openapi.yml
  format: yaml
  label: Amazon MemoryDB Memorydb Multi Region Cluster API
  slug: amazon-memorydb-multi-region-cluster-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-memorydb/openapi/amazon-memorydb-multi-region-cluster-api-openapi.yml
- filename: amazon-memorydb-operations-api-openapi.yml
  format: yaml
  label: Amazon MemoryDB Memorydb Operations API
  slug: amazon-memorydb-operations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-memorydb/openapi/amazon-memorydb-operations-api-openapi.yml
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: amazon.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - apple
  - atlassian
  - cisco
  - facebook
  - google
  - microsoft
  - stripe
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: amazonaws.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - atlassian
  - google
hosts:
- cert_expires: Mar  4 23:59:59 2027 GMT
  host: aws.amazon.com
  hsts: true
  hsts_max_age: 47304000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Apr  1 23:59:59 2027 GMT
  host: memory-db.us-east-1.amazonaws.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Amazon MemoryDB Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Amazon MemoryDB, probed live across 2 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Amazon MemoryDB
provider_slug: amazon-memorydb
slug: amazon-memorydb-domain-security
source_filename: amazon-memorydb-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: aws.amazon.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  4 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 47304000\n- host: memory-db.us-east-1.amazonaws.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr  1 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: amazon.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - apple\n  - atlassian\n  - cisco\n  - facebook\n  - google\n  - microsoft\n  - stripe\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: amazonaws.com\n  dnssec: false\n\
  \  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - atlassian\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/amazon-memorydb/security/amazon-memorydb-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Amazon Web Services
- Database
- Redis
- In-Memory
---
