---
api_specs:
- filename: amazon-documentdb-amazon-documentdb-api-api-openapi.yml
  format: yaml
  label: Amazon DocumentDB Amazon DocumentDB API
  slug: amazon-documentdb-amazon-documentdb-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-documentdb/openapi/amazon-documentdb-amazon-documentdb-api-api-openapi.yml
- filename: amazon-documentdb-db-cluster-api-openapi.yml
  format: yaml
  label: Amazon DocumentDB Documentdb Db Cluster API
  slug: amazon-documentdb-db-cluster-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-documentdb/openapi/amazon-documentdb-db-cluster-api-openapi.yml
- filename: amazon-documentdb-db-cluster-parameter-group-api-openapi.yml
  format: yaml
  label: Amazon DocumentDB Documentdb Db Cluster Parameter Group API
  slug: amazon-documentdb-db-cluster-parameter-group-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-documentdb/openapi/amazon-documentdb-db-cluster-parameter-group-api-openapi.yml
- filename: amazon-documentdb-db-cluster-snapshot-api-openapi.yml
  format: yaml
  label: Amazon DocumentDB Documentdb Db Cluster Snapshot API
  slug: amazon-documentdb-db-cluster-snapshot-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-documentdb/openapi/amazon-documentdb-db-cluster-snapshot-api-openapi.yml
- filename: amazon-documentdb-db-subnet-group-api-openapi.yml
  format: yaml
  label: Amazon DocumentDB Documentdb Db Subnet Group API
  slug: amazon-documentdb-db-subnet-group-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-documentdb/openapi/amazon-documentdb-db-subnet-group-api-openapi.yml
- filename: amazon-documentdb-event-subscription-api-openapi.yml
  format: yaml
  label: Amazon DocumentDB Documentdb Event Subscription API
  slug: amazon-documentdb-event-subscription-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-documentdb/openapi/amazon-documentdb-event-subscription-api-openapi.yml
- filename: amazon-documentdb-global-cluster-api-openapi.yml
  format: yaml
  label: Amazon DocumentDB Documentdb Global Cluster API
  slug: amazon-documentdb-global-cluster-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-documentdb/openapi/amazon-documentdb-global-cluster-api-openapi.yml
- filename: amazon-documentdb-operations-api-openapi.yml
  format: yaml
  label: Amazon DocumentDB Documentdb Operations API
  slug: amazon-documentdb-operations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-documentdb/openapi/amazon-documentdb-operations-api-openapi.yml
- filename: amazon-documentdb-tag-api-openapi.yml
  format: yaml
  label: Amazon DocumentDB Documentdb Tag API
  slug: amazon-documentdb-tag-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-documentdb/openapi/amazon-documentdb-tag-api-openapi.yml
- filename: amazon-documentdb-cluster-api-openapi.yml
  format: yaml
  label: Amazon DocumentDB Documentdb Cluster API
  slug: amazon-documentdb-cluster-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-documentdb/openapi/amazon-documentdb-cluster-api-openapi.yml
- filename: amazon-documentdb-cluster-snapshot-api-openapi.yml
  format: yaml
  label: Amazon DocumentDB Documentdb Cluster Snapshot API
  slug: amazon-documentdb-cluster-snapshot-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-documentdb/openapi/amazon-documentdb-cluster-snapshot-api-openapi.yml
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
- cert_expires: Jan 30 23:59:59 2027 GMT
  host: rds.amazonaws.com
  hsts: true
  hsts_max_age: 47304000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Amazon DocumentDB Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Amazon DocumentDB, probed live across 2 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Amazon DocumentDB
provider_slug: amazon-documentdb
slug: amazon-documentdb-domain-security
source_filename: amazon-documentdb-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: aws.amazon.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  4 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 47304000\n- host: rds.amazonaws.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 30 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 47304000\ndomains:\n- domain: amazon.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - apple\n  - atlassian\n  - cisco\n  - facebook\n  - google\n  - microsoft\n  - stripe\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: amazonaws.com\n  dnssec:\
  \ false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - atlassian\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/amazon-documentdb/security/amazon-documentdb-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Amazon Web Services
- Database
- Document Database
- DocumentDB
- Managed Database
- MongoDB
- NoSQL
---
