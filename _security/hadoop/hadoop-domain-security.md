---
api_specs:
- filename: hadoop-webhdfs-api-openapi.yml
  format: yaml
  label: Apache Hadoop WebHDFS API
  slug: hadoop-webhdfs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hadoop/openapi/hadoop-webhdfs-api-openapi.yml
- filename: hadoop-yarn-applications-api-openapi.yml
  format: yaml
  label: Apache Hadoop YARN Applications API
  slug: hadoop-yarn-applications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hadoop/openapi/hadoop-yarn-applications-api-openapi.yml
- filename: hadoop-yarn-cluster-api-openapi.yml
  format: yaml
  label: Apache Hadoop YARN Cluster API
  slug: hadoop-yarn-cluster-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hadoop/openapi/hadoop-yarn-cluster-api-openapi.yml
- filename: hadoop-yarn-nodes-api-openapi.yml
  format: yaml
  label: Apache Hadoop YARN Nodes API
  slug: hadoop-yarn-nodes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hadoop/openapi/hadoop-yarn-nodes-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "ssl.com"
  - 0 iodef "mailto:root@apache.org"
  - 0 issue "globalsign.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "sectigo.com"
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
  host: hadoop.apache.org
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Apache Hadoop Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Apache Hadoop, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Apache Hadoop
provider_slug: hadoop
slug: hadoop-domain-security
source_filename: hadoop-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: hadoop.apache.org\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 20 20:48:06 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: apache.org\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"ssl.com\"\n  - 0 iodef \"mailto:root@apache.org\"\n  - 0 issue \"globalsign.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"sectigo.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - atlassian\n  - google\n  - microsoft\n  mx: 6\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/hadoop/security/hadoop-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Big Data
- Data Processing
- Distributed Computing
- HDFS
- MapReduce
- Open Source
---
