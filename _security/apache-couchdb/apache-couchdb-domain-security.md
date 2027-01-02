---
api_specs:
- filename: apache-couchdb-authentication-api-openapi.yml
  format: yaml
  label: Apache CouchDB Authentication API
  slug: apache-couchdb-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apache-couchdb/openapi/apache-couchdb-authentication-api-openapi.yml
- filename: apache-couchdb-changes-api-openapi.yml
  format: yaml
  label: Apache CouchDB Changes API
  slug: apache-couchdb-changes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apache-couchdb/openapi/apache-couchdb-changes-api-openapi.yml
- filename: apache-couchdb-cluster-api-openapi.yml
  format: yaml
  label: Apache CouchDB Cluster API
  slug: apache-couchdb-cluster-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apache-couchdb/openapi/apache-couchdb-cluster-api-openapi.yml
- filename: apache-couchdb-database-api-openapi.yml
  format: yaml
  label: Apache CouchDB Database API
  slug: apache-couchdb-database-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apache-couchdb/openapi/apache-couchdb-database-api-openapi.yml
- filename: apache-couchdb-design-documents-api-openapi.yml
  format: yaml
  label: Apache CouchDB Design Documents API
  slug: apache-couchdb-design-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apache-couchdb/openapi/apache-couchdb-design-documents-api-openapi.yml
- filename: apache-couchdb-documents-api-openapi.yml
  format: yaml
  label: Apache CouchDB Documents API
  slug: apache-couchdb-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apache-couchdb/openapi/apache-couchdb-documents-api-openapi.yml
- filename: apache-couchdb-mango-api-openapi.yml
  format: yaml
  label: Apache CouchDB Mango API
  slug: apache-couchdb-mango-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apache-couchdb/openapi/apache-couchdb-mango-api-openapi.yml
- filename: apache-couchdb-replication-api-openapi.yml
  format: yaml
  label: Apache CouchDB Replication API
  slug: apache-couchdb-replication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apache-couchdb/openapi/apache-couchdb-replication-api-openapi.yml
- filename: apache-couchdb-server-api-openapi.yml
  format: yaml
  label: Apache CouchDB Server API
  slug: apache-couchdb-server-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apache-couchdb/openapi/apache-couchdb-server-api-openapi.yml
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
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  domain: couchdb.org
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 20 20:48:06 2027 GMT
  host: couchdb.apache.org
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 29 19:09:10 2027 GMT
  host: docs.couchdb.org
  hsts: false
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Apache CouchDB Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Apache CouchDB, probed live across 2 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Apache CouchDB
provider_slug: apache-couchdb
slug: apache-couchdb-domain-security
source_filename: apache-couchdb-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: couchdb.apache.org\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 20 20:48:06 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.couchdb.org\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 29 19:09:10 2027 GMT\n  hsts: false\ndomains:\n- domain: apache.org\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"sectigo.com\"\n  - 0 issue \"ssl.com\"\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"ssl.com\"\n  - 0 iodef \"mailto:root@apache.org\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - atlassian\n  - google\n  - microsoft\n  mx: 6\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc:\
  \ true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: couchdb.org\n  dnssec: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/apache-couchdb/security/apache-couchdb-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Apache
- Database
- Document Store
- JSON
- NoSQL
- Open Source
- Replication
- REST
---
