---
api_specs:
- filename: amazon-dms-endpoints-api-openapi.yml
  format: yaml
  label: Amazon DMS Endpoints API
  slug: amazon-dms-endpoints-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-dms/openapi/amazon-dms-endpoints-api-openapi.yml
- filename: amazon-dms-replication-instances-api-openapi.yml
  format: yaml
  label: Amazon DMS Replication Instances API
  slug: amazon-dms-replication-instances-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-dms/openapi/amazon-dms-replication-instances-api-openapi.yml
- filename: amazon-dms-replication-tasks-api-openapi.yml
  format: yaml
  label: Amazon DMS Replication Tasks API
  slug: amazon-dms-replication-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-dms/openapi/amazon-dms-replication-tasks-api-openapi.yml
- filename: amazon-dms-aws-database-migration-service-api-openapi.yml
  format: yaml
  label: Amazon DMS AWS Database Migration Service API
  slug: amazon-dms-aws-database-migration-service-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-dms/openapi/amazon-dms-aws-database-migration-service-api-openapi.yml
- filename: amazon-dms-data-migration-api-openapi.yml
  format: yaml
  label: Amazon DMS Dms Data Migration API
  slug: amazon-dms-data-migration-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-dms/openapi/amazon-dms-data-migration-api-openapi.yml
- filename: amazon-dms-data-provider-api-openapi.yml
  format: yaml
  label: Amazon DMS Dms Data Provider API
  slug: amazon-dms-data-provider-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-dms/openapi/amazon-dms-data-provider-api-openapi.yml
- filename: amazon-dms-instance-profile-api-openapi.yml
  format: yaml
  label: Amazon DMS Dms Instance Profile API
  slug: amazon-dms-instance-profile-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-dms/openapi/amazon-dms-instance-profile-api-openapi.yml
- filename: amazon-dms-metadata-model-assessment-api-openapi.yml
  format: yaml
  label: Amazon DMS Dms Metadata Model Assessment API
  slug: amazon-dms-metadata-model-assessment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-dms/openapi/amazon-dms-metadata-model-assessment-api-openapi.yml
- filename: amazon-dms-metadata-model-conversion-api-openapi.yml
  format: yaml
  label: Amazon DMS Dms Metadata Model Conversion API
  slug: amazon-dms-metadata-model-conversion-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-dms/openapi/amazon-dms-metadata-model-conversion-api-openapi.yml
- filename: amazon-dms-metadata-model-creation-api-openapi.yml
  format: yaml
  label: Amazon DMS Dms Metadata Model Creation API
  slug: amazon-dms-metadata-model-creation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-dms/openapi/amazon-dms-metadata-model-creation-api-openapi.yml
- filename: amazon-dms-migration-project-api-openapi.yml
  format: yaml
  label: Amazon DMS Dms Migration Project API
  slug: amazon-dms-migration-project-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-dms/openapi/amazon-dms-migration-project-api-openapi.yml
- filename: amazon-dms-operations-api-openapi.yml
  format: yaml
  label: Amazon DMS Dms Operations API
  slug: amazon-dms-operations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-dms/openapi/amazon-dms-operations-api-openapi.yml
- filename: amazon-dms-replication-api-openapi.yml
  format: yaml
  label: Amazon DMS Dms Replication API
  slug: amazon-dms-replication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-dms/openapi/amazon-dms-replication-api-openapi.yml
- filename: amazon-dms-replication-config-api-openapi.yml
  format: yaml
  label: Amazon DMS Dms Replication Config API
  slug: amazon-dms-replication-config-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-dms/openapi/amazon-dms-replication-config-api-openapi.yml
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
- host: dms.amazonaws.com
  https: false
  https_record:
    present: false
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Amazon DMS Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Amazon DMS, probed live across 2 host(s) and 2 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Amazon DMS
provider_slug: amazon-dms
slug: amazon-dms-domain-security
source_filename: amazon-dms-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: aws.amazon.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  4 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 47304000\n- host: dms.amazonaws.com\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: amazon.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - apple\n  - atlassian\n  - cisco\n  - facebook\n  - google\n  - microsoft\n  - stripe\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: amazonaws.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - atlassian\n\
  \  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/amazon-dms/security/amazon-dms-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Amazon Web Services
- Data Replication
- Database
- Database Migration
- Migration
---
