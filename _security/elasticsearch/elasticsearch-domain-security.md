---
api_specs:
- filename: elasticsearch-cat-api-openapi.yml
  format: yaml
  label: Elasticsearch Cat API
  slug: elasticsearch-cat-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elasticsearch/openapi/elasticsearch-cat-api-openapi.yml
- filename: elasticsearch-cluster-api-openapi.yml
  format: yaml
  label: Elasticsearch Cluster API
  slug: elasticsearch-cluster-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elasticsearch/openapi/elasticsearch-cluster-api-openapi.yml
- filename: elasticsearch-document-api-openapi.yml
  format: yaml
  label: Elasticsearch Document API
  slug: elasticsearch-document-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elasticsearch/openapi/elasticsearch-document-api-openapi.yml
- filename: elasticsearch-index-api-openapi.yml
  format: yaml
  label: Elasticsearch Index API
  slug: elasticsearch-index-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elasticsearch/openapi/elasticsearch-index-api-openapi.yml
- filename: elasticsearch-search-api-openapi.yml
  format: yaml
  label: Elasticsearch Search API
  slug: elasticsearch-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elasticsearch/openapi/elasticsearch-search-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: elastic.co
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - adobe
  - anthropic
  - atlassian
  - cisco
  - docusign
  - facebook
  - globalsign
  - google
  - openai
  - postman
  - stripe
hosts:
- cert_expires: May 15 20:11:34 2027 GMT
  host: www.elastic.co
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Elasticsearch Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Elasticsearch, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Elasticsearch
provider_slug: elasticsearch
slug: elasticsearch-domain-security
source_filename: elasticsearch-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.elastic.co\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 15 20:11:34 2027 GMT\n  hsts: false\ndomains:\n- domain: elastic.co\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - adobe\n  - anthropic\n  - atlassian\n  - cisco\n  - docusign\n  - facebook\n  - globalsign\n  - google\n  - openai\n  - postman\n  - stripe\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/elasticsearch/security/elasticsearch-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Analytics
- Database
- Full-Text Search
- NoSQL
- Search
---
