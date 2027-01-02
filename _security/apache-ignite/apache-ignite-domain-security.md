---
api_specs:
- filename: apache-ignite-clusterconfiguration-api-openapi.yml
  format: yaml
  label: Apache Ignite Cluster Configuration API
  slug: apache-ignite-clusterconfiguration-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apache-ignite/openapi/apache-ignite-clusterconfiguration-api-openapi.yml
- filename: apache-ignite-clustermetric-api-openapi.yml
  format: yaml
  label: Apache Ignite Cluster Metric API
  slug: apache-ignite-clustermetric-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apache-ignite/openapi/apache-ignite-clustermetric-api-openapi.yml
- filename: apache-ignite-compute-api-openapi.yml
  format: yaml
  label: Apache Ignite Compute API
  slug: apache-ignite-compute-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apache-ignite/openapi/apache-ignite-compute-api-openapi.yml
- filename: apache-ignite-deployment-api-openapi.yml
  format: yaml
  label: Apache Ignite Deployment API
  slug: apache-ignite-deployment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apache-ignite/openapi/apache-ignite-deployment-api-openapi.yml
- filename: apache-ignite-nodemanagement-api-openapi.yml
  format: yaml
  label: Apache Ignite Node Management API
  slug: apache-ignite-nodemanagement-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apache-ignite/openapi/apache-ignite-nodemanagement-api-openapi.yml
- filename: apache-ignite-nodemetric-api-openapi.yml
  format: yaml
  label: Apache Ignite Node Metric API
  slug: apache-ignite-nodemetric-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apache-ignite/openapi/apache-ignite-nodemetric-api-openapi.yml
- filename: apache-ignite-recovery-api-openapi.yml
  format: yaml
  label: Apache Ignite Recovery API
  slug: apache-ignite-recovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apache-ignite/openapi/apache-ignite-recovery-api-openapi.yml
- filename: apache-ignite-sql-api-openapi.yml
  format: yaml
  label: Apache Ignite Sql API
  slug: apache-ignite-sql-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apache-ignite/openapi/apache-ignite-sql-api-openapi.yml
- filename: apache-ignite-system-api-openapi.yml
  format: yaml
  label: Apache Ignite System API
  slug: apache-ignite-system-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apache-ignite/openapi/apache-ignite-system-api-openapi.yml
- filename: apache-ignite-topology-api-openapi.yml
  format: yaml
  label: Apache Ignite Topology API
  slug: apache-ignite-topology-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apache-ignite/openapi/apache-ignite-topology-api-openapi.yml
- filename: apache-ignite-transactions-api-openapi.yml
  format: yaml
  label: Apache Ignite Transactions API
  slug: apache-ignite-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apache-ignite/openapi/apache-ignite-transactions-api-openapi.yml
- filename: apache-ignite-cluster-management-api-openapi.yml
  format: yaml
  label: Apache Ignite Cluster Management API
  slug: apache-ignite-cluster-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apache-ignite/openapi/apache-ignite-cluster-management-api-openapi.yml
- filename: apache-ignite-node-configuration-api-openapi.yml
  format: yaml
  label: Apache Ignite Node Configuration API
  slug: apache-ignite-node-configuration-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apache-ignite/openapi/apache-ignite-node-configuration-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "sectigo.com"
  - 0 issue "ssl.com"
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "ssl.com"
  - 0 iodef "mailto:root@apache.org"
  - 0 issue "globalsign.com"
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
  host: www.apache.org
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 20 20:48:06 2027 GMT
  host: ignite.apache.org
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
name: Apache Ignite Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Apache Ignite, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Apache Ignite
provider_slug: apache-ignite
slug: apache-ignite-domain-security
source_filename: apache-ignite-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.apache.org\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 20 20:48:06 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: ignite.apache.org\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 20 20:48:06 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: apache.org\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"sectigo.com\"\n  - 0 issue \"ssl.com\"\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"ssl.com\"\n  - 0 iodef \"mailto:root@apache.org\"\n  - 0 issue \"globalsign.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - atlassian\n  - google\n  - microsoft\n  mx: 6\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked:\
  \ '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/apache-ignite/security/apache-ignite-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Caching
- Compute Grid
- Distributed Database
- In-Memory
- Open Source
- SQL
---
