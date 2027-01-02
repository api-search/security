---
api_specs:
- filename: apache-shardingsphere-cluster-api-openapi.yml
  format: yaml
  label: Apache ShardingSphere Cluster API
  slug: apache-shardingsphere-cluster-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apache-shardingsphere/openapi/apache-shardingsphere-cluster-api-openapi.yml
- filename: apache-shardingsphere-databases-api-openapi.yml
  format: yaml
  label: Apache ShardingSphere Databases API
  slug: apache-shardingsphere-databases-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apache-shardingsphere/openapi/apache-shardingsphere-databases-api-openapi.yml
- filename: apache-shardingsphere-readwritesplitting-api-openapi.yml
  format: yaml
  label: Apache ShardingSphere ReadwriteSplitting API
  slug: apache-shardingsphere-readwritesplitting-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apache-shardingsphere/openapi/apache-shardingsphere-readwritesplitting-api-openapi.yml
- filename: apache-shardingsphere-shardingrules-api-openapi.yml
  format: yaml
  label: Apache ShardingSphere ShardingRules API
  slug: apache-shardingsphere-shardingrules-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apache-shardingsphere/openapi/apache-shardingsphere-shardingrules-api-openapi.yml
- filename: apache-shardingsphere-data-sources-api-openapi.yml
  format: yaml
  label: Apache ShardingSphere Data Sources API
  slug: apache-shardingsphere-data-sources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apache-shardingsphere/openapi/apache-shardingsphere-data-sources-api-openapi.yml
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
- cert_expires: Mar 10 19:48:00 2027 GMT
  host: apache.org
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 20 20:48:06 2027 GMT
  host: shardingsphere.apache.org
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
name: Apache ShardingSphere Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Apache ShardingSphere, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Apache ShardingSphere
provider_slug: apache-shardingsphere
slug: apache-shardingsphere-domain-security
source_filename: apache-shardingsphere-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: apache.org\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 10 19:48:00 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: shardingsphere.apache.org\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 20 20:48:06 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: apache.org\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"ssl.com\"\n  - 0 iodef \"mailto:root@apache.org\"\n  - 0 issue \"globalsign.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"sectigo.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - atlassian\n  - google\n  - microsoft\n  mx: 6\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n\
  \    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/apache-shardingsphere/security/apache-shardingsphere-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Database
- Distributed SQL
- Read-Write Splitting
- Sharding
- SQL
- Apache
- Open Source
---
