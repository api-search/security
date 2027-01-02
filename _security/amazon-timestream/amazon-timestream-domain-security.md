---
api_specs:
- filename: amazon-timestream-databases-api-openapi.yml
  format: yaml
  label: Amazon Timestream Databases API
  slug: amazon-timestream-databases-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-timestream/openapi/amazon-timestream-databases-api-openapi.yml
- filename: amazon-timestream-query-api-openapi.yml
  format: yaml
  label: Amazon Timestream Query API
  slug: amazon-timestream-query-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-timestream/openapi/amazon-timestream-query-api-openapi.yml
- filename: amazon-timestream-tables-api-openapi.yml
  format: yaml
  label: Amazon Timestream Tables API
  slug: amazon-timestream-tables-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-timestream/openapi/amazon-timestream-tables-api-openapi.yml
- filename: amazon-timestream-write-api-openapi.yml
  format: yaml
  label: Amazon Timestream Write API
  slug: amazon-timestream-write-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-timestream/openapi/amazon-timestream-write-api-openapi.yml
- filename: amazon-timestream-batch-load-task-api-openapi.yml
  format: yaml
  label: Amazon Timestream Timestream Batch Load Task API
  slug: amazon-timestream-batch-load-task-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-timestream/openapi/amazon-timestream-batch-load-task-api-openapi.yml
- filename: amazon-timestream-operations-api-openapi.yml
  format: yaml
  label: Amazon Timestream Timestream Operations API
  slug: amazon-timestream-operations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-timestream/openapi/amazon-timestream-operations-api-openapi.yml
- filename: amazon-timestream-scheduled-query-api-openapi.yml
  format: yaml
  label: Amazon Timestream Timestream Scheduled Query API
  slug: amazon-timestream-scheduled-query-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-timestream/openapi/amazon-timestream-scheduled-query-api-openapi.yml
- filename: amazon-timestream-db-backup-api-openapi.yml
  format: yaml
  label: Amazon Timestream Timestream Db Backup API
  slug: amazon-timestream-db-backup-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-timestream/openapi/amazon-timestream-db-backup-api-openapi.yml
- filename: amazon-timestream-db-cluster-api-openapi.yml
  format: yaml
  label: Amazon Timestream Timestream Db Cluster API
  slug: amazon-timestream-db-cluster-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-timestream/openapi/amazon-timestream-db-cluster-api-openapi.yml
- filename: amazon-timestream-db-instance-api-openapi.yml
  format: yaml
  label: Amazon Timestream Timestream Db Instance API
  slug: amazon-timestream-db-instance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-timestream/openapi/amazon-timestream-db-instance-api-openapi.yml
- filename: amazon-timestream-db-parameter-group-api-openapi.yml
  format: yaml
  label: Amazon Timestream Timestream Db Parameter Group API
  slug: amazon-timestream-db-parameter-group-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-timestream/openapi/amazon-timestream-db-parameter-group-api-openapi.yml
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
- host: ingest.timestream.amazonaws.com
  https: false
  https_record:
    present: false
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Amazon Timestream Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Amazon Timestream, probed live across 2 host(s) and 2 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Amazon Timestream
provider_slug: amazon-timestream
slug: amazon-timestream-domain-security
source_filename: amazon-timestream-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: aws.amazon.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  4 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 47304000\n- host: ingest.timestream.amazonaws.com\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: amazon.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - apple\n  - atlassian\n  - cisco\n  - facebook\n  - google\n  - microsoft\n  - stripe\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: amazonaws.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n\
  \  - atlassian\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/amazon-timestream/security/amazon-timestream-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Amazon Web Services
- Database
- IoT
- Time Series
---
