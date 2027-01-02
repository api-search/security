---
api_specs:
- filename: apache-hbase-regions-api-openapi.yml
  format: yaml
  label: Apache HBase Regions API
  slug: apache-hbase-regions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apache-hbase/openapi/apache-hbase-regions-api-openapi.yml
- filename: apache-hbase-rows-api-openapi.yml
  format: yaml
  label: Apache HBase Rows API
  slug: apache-hbase-rows-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apache-hbase/openapi/apache-hbase-rows-api-openapi.yml
- filename: apache-hbase-scans-api-openapi.yml
  format: yaml
  label: Apache HBase Scans API
  slug: apache-hbase-scans-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apache-hbase/openapi/apache-hbase-scans-api-openapi.yml
- filename: apache-hbase-tables-api-openapi.yml
  format: yaml
  label: Apache HBase Tables API
  slug: apache-hbase-tables-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apache-hbase/openapi/apache-hbase-tables-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issuewild "ssl.com"
  - 0 iodef "mailto:root@apache.org"
  - 0 issue "globalsign.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "sectigo.com"
  - 0 issue "ssl.com"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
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
  host: www.apache.org
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 20 20:48:06 2027 GMT
  host: hbase.apache.org
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Apache HBase Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Apache HBase, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Apache HBase
provider_slug: apache-hbase
slug: apache-hbase-domain-security
source_filename: apache-hbase-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.apache.org\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 20 20:48:06 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: hbase.apache.org\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 20 20:48:06 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: apache.org\n  dnssec: false\n  caa:\n  - 0 issuewild \"ssl.com\"\n  - 0 iodef \"mailto:root@apache.org\"\n  - 0 issue \"globalsign.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"sectigo.com\"\n  - 0 issue \"ssl.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - atlassian\n  - google\n  - microsoft\n  mx: 6\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published:\
  \ false\n"
source_yaml_url: https://artifacts.apis.io/apache-hbase/security/apache-hbase-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Apache
- Big Data
- Bigtable
- Database
- Hadoop
- NoSQL
- Open Source
- Wide Column
---
