---
api_specs:
- filename: flink-checkpoints-api-openapi.yml
  format: yaml
  label: Apache Flink Checkpoints API
  slug: flink-checkpoints-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flink/openapi/flink-checkpoints-api-openapi.yml
- filename: flink-cluster-api-openapi.yml
  format: yaml
  label: Apache Flink Cluster API
  slug: flink-cluster-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flink/openapi/flink-cluster-api-openapi.yml
- filename: flink-datasets-api-openapi.yml
  format: yaml
  label: Apache Flink Datasets API
  slug: flink-datasets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flink/openapi/flink-datasets-api-openapi.yml
- filename: flink-jobs-api-openapi.yml
  format: yaml
  label: Apache Flink Jobs API
  slug: flink-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flink/openapi/flink-jobs-api-openapi.yml
- filename: flink-jars-api-openapi.yml
  format: yaml
  label: Apache Flink JA Rs API
  slug: flink-jars-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flink/openapi/flink-jars-api-openapi.yml
- filename: flink-job-manager-api-openapi.yml
  format: yaml
  label: Apache Flink Job Manager API
  slug: flink-job-manager-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flink/openapi/flink-job-manager-api-openapi.yml
- filename: flink-task-managers-api-openapi.yml
  format: yaml
  label: Apache Flink Task Managers API
  slug: flink-task-managers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flink/openapi/flink-task-managers-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "letsencrypt.org"
  - 0 issue "sectigo.com"
  - 0 issue "ssl.com"
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "ssl.com"
  - 0 iodef "mailto:root@apache.org"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: apache.org
  mta_sts: false
  mx: 6
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - atlassian
  - google
  - microsoft
hosts:
- cert_expires: Feb 20 20:48:06 2027 GMT
  host: flink.apache.org
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  2 11:03:04 2027 GMT
  host: nightlies.apache.org
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Apache Flink Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Apache Flink, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Apache Flink
provider_slug: flink
slug: flink-domain-security
source_filename: flink-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: flink.apache.org\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 20 20:48:06 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: nightlies.apache.org\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  2 11:03:04 2027 GMT\n  hsts: false\ndomains:\n- domain: apache.org\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"sectigo.com\"\n  - 0 issue \"ssl.com\"\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"ssl.com\"\n  - 0 iodef \"mailto:root@apache.org\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - atlassian\n  - google\n  - microsoft\n  mx: 6\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n\
  \    published: false\n"
source_yaml_url: https://artifacts.apis.io/flink/security/flink-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Big Data
- Distributed Computing
- Real-Time Analytics
- Stream Processing
- Workflows
---
