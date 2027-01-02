---
api_specs:
- filename: mongodb-atlas-clusters-api-openapi.yml
  format: yaml
  label: MongoDB Atlas Clusters API
  slug: mongodb-atlas-clusters-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mongodb-atlas/openapi/mongodb-atlas-clusters-api-openapi.yml
- filename: mongodb-atlas-database-users-api-openapi.yml
  format: yaml
  label: MongoDB Atlas Database Users API
  slug: mongodb-atlas-database-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mongodb-atlas/openapi/mongodb-atlas-database-users-api-openapi.yml
- filename: mongodb-atlas-organizations-api-openapi.yml
  format: yaml
  label: MongoDB Atlas Organizations API
  slug: mongodb-atlas-organizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mongodb-atlas/openapi/mongodb-atlas-organizations-api-openapi.yml
- filename: mongodb-atlas-projects-api-openapi.yml
  format: yaml
  label: MongoDB Atlas Projects API
  slug: mongodb-atlas-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mongodb-atlas/openapi/mongodb-atlas-projects-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: mongodb.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - adobe
  - anthropic
  - apple
  - atlassian
  - cisco
  - google
  - microsoft
  - miro
  - openai
  - stripe
hosts:
- cert_expires: Jun 23 18:22:12 2027 GMT
  host: www.mongodb.com
  hsts: false
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb  7 12:22:58 2027 GMT
  host: cloud.mongodb.com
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
name: MongoDB Atlas Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for MongoDB Atlas, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: MongoDB Atlas
provider_slug: mongodb-atlas
slug: mongodb-atlas-domain-security
source_filename: mongodb-atlas-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.mongodb.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 23 18:22:12 2027 GMT\n  hsts: false\n- host: cloud.mongodb.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  7 12:22:58 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: mongodb.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - adobe\n  - anthropic\n  - apple\n  - atlassian\n  - cisco\n  - google\n  - microsoft\n  - miro\n  - openai\n  - stripe\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/mongodb-atlas/security/mongodb-atlas-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Database
- Document Database
- NoSQL
- MongoDB
- Cloud Database
- Database-as-a-Service
- Vector Search
- Atlas
---
