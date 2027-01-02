---
api_specs:
- filename: swagger.html
  format: yaml
  label: Cassandra REST API (Stargate)
  slug: cassandra-rest-api-stargate
  spec_type: OpenAPI
  url: https://stargate.io/docs/latest/develop/api-rest/swagger.html
- filename: cassandra-columns-api-openapi.yml
  format: yaml
  label: Apache Cassandra Columns API
  slug: cassandra-columns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cassandra/openapi/cassandra-columns-api-openapi.yml
- filename: cassandra-indexes-api-openapi.yml
  format: yaml
  label: Apache Cassandra Indexes API
  slug: cassandra-indexes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cassandra/openapi/cassandra-indexes-api-openapi.yml
- filename: cassandra-keyspaces-api-openapi.yml
  format: yaml
  label: Apache Cassandra Keyspaces API
  slug: cassandra-keyspaces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cassandra/openapi/cassandra-keyspaces-api-openapi.yml
- filename: cassandra-rows-api-openapi.yml
  format: yaml
  label: Apache Cassandra Rows API
  slug: cassandra-rows-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cassandra/openapi/cassandra-rows-api-openapi.yml
- filename: cassandra-tables-api-openapi.yml
  format: yaml
  label: Apache Cassandra Tables API
  slug: cassandra-tables-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cassandra/openapi/cassandra-tables-api-openapi.yml
- filename: cassandra-types-api-openapi.yml
  format: yaml
  label: Apache Cassandra Types API
  slug: cassandra-types-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cassandra/openapi/cassandra-types-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "ssl.com"
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "ssl.com"
  - 0 iodef "mailto:root@apache.org"
  - 0 issue "globalsign.com"
  - 0 issue "letsencrypt.org"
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
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: stargate.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 20 20:48:06 2027 GMT
  host: cassandra.apache.org
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 20 06:21:51 2027 GMT
  host: stargate.io
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Apache Cassandra Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Apache Cassandra, probed live across 2 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Apache Cassandra
provider_slug: cassandra
slug: cassandra-domain-security
source_filename: cassandra-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: cassandra.apache.org\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 20 20:48:06 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: stargate.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 20 06:21:51 2027 GMT\n  hsts: false\ndomains:\n- domain: apache.org\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"ssl.com\"\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"ssl.com\"\n  - 0 iodef \"mailto:root@apache.org\"\n  - 0 issue \"globalsign.com\"\n  - 0 issue \"letsencrypt.org\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - atlassian\n  - google\n  - microsoft\n  mx: 6\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n\
  \    published: false\n- domain: stargate.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/cassandra/security/cassandra-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Apache
- Big Data
- Database
- Distributed
- NoSQL
- Open Source
---
