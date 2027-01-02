---
api_specs:
- filename: scylladb-account-api-openapi.yml
  format: yaml
  label: ScyllaDB Account API
  slug: scylladb-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scylladb/openapi/scylladb-account-api-openapi.yml
- filename: scylladb-account-cluster-network-api-openapi.yml
  format: yaml
  label: ScyllaDB Account Cluster Network API
  slug: scylladb-account-cluster-network-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scylladb/openapi/scylladb-account-cluster-network-api-openapi.yml
- filename: scylladb-account-network-cluster-connection-api-openapi.yml
  format: yaml
  label: ScyllaDB Account network cluster connection API
  slug: scylladb-account-network-cluster-connection-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scylladb/openapi/scylladb-account-network-cluster-connection-api-openapi.yml
- filename: scylladb-cluster-api-openapi.yml
  format: yaml
  label: ScyllaDB Cluster API
  slug: scylladb-cluster-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scylladb/openapi/scylladb-cluster-api-openapi.yml
- filename: scylladb-cluster-request-api-openapi.yml
  format: yaml
  label: ScyllaDB Cluster Request API
  slug: scylladb-cluster-request-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scylladb/openapi/scylladb-cluster-request-api-openapi.yml
- filename: scylladb-deployment-api-openapi.yml
  format: yaml
  label: ScyllaDB Deployment API
  slug: scylladb-deployment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scylladb/openapi/scylladb-deployment-api-openapi.yml
- filename: scylladb-pricing-api-openapi.yml
  format: yaml
  label: ScyllaDB Pricing API
  slug: scylladb-pricing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scylladb/openapi/scylladb-pricing-api-openapi.yml
- filename: scylladb-vector-search-api-openapi.yml
  format: yaml
  label: ScyllaDB Vector Search API
  slug: scylladb-vector-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scylladb/openapi/scylladb-vector-search-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "godaddy.com"
  - 0 issue "amazon.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "digicert.com; cansignhttpexchanges=yes"
  - 0 issue "amazontrust.com"
  - 0 issue "awstrust.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: scylladb.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - atlassian
  - docusign
  - facebook
  - google
  - microsoft
  - openai
  - stripe
hosts:
- cert_expires: Mar 13 13:59:45 2027 GMT
  host: www.scylladb.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 24 22:34:18 2027 GMT
  host: docs.scylladb.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 25 02:15:17 2027 GMT
  host: cloud.docs.scylladb.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: ScyllaDB Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for ScyllaDB, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: ScyllaDB
provider_slug: scylladb
slug: scylladb-domain-security
source_filename: scylladb-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.scylladb.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 13 13:59:45 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.scylladb.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 24 22:34:18 2027 GMT\n  hsts: false\n- host: cloud.docs.scylladb.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 25 02:15:17 2027 GMT\n  hsts: false\ndomains:\n- domain: scylladb.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"godaddy.com\"\n  - 0 issue \"amazon.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issue \"amazontrust.com\"\n  - 0 issue \"awstrust.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n\
  \  - atlassian\n  - docusign\n  - facebook\n  - google\n  - microsoft\n  - openai\n  - stripe\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/scylladb/security/scylladb-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Database
- NoSQL
- Cassandra Compatible
- DynamoDB Compatible
- Distributed Database
- Real-Time
- Vector Search
- Cloud Database
---
