---
api_specs:
- filename: conceptnet-concepts-api-openapi.yml
  format: yaml
  label: ConceptNet Concepts API
  slug: conceptnet-concepts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/conceptnet/openapi/conceptnet-concepts-api-openapi.yml
- filename: conceptnet-edges-api-openapi.yml
  format: yaml
  label: ConceptNet Edges API
  slug: conceptnet-edges-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/conceptnet/openapi/conceptnet-edges-api-openapi.yml
- filename: conceptnet-query-api-openapi.yml
  format: yaml
  label: ConceptNet Query API
  slug: conceptnet-query-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/conceptnet/openapi/conceptnet-query-api-openapi.yml
- filename: conceptnet-relations-api-openapi.yml
  format: yaml
  label: ConceptNet Relations API
  slug: conceptnet-relations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/conceptnet/openapi/conceptnet-relations-api-openapi.yml
- filename: conceptnet-similarity-api-openapi.yml
  format: yaml
  label: ConceptNet Similarity API
  slug: conceptnet-similarity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/conceptnet/openapi/conceptnet-similarity-api-openapi.yml
- filename: conceptnet-sources-api-openapi.yml
  format: yaml
  label: ConceptNet Sources API
  slug: conceptnet-sources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/conceptnet/openapi/conceptnet-sources-api-openapi.yml
- filename: conceptnet-utilities-api-openapi.yml
  format: yaml
  label: ConceptNet Utilities API
  slug: conceptnet-utilities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/conceptnet/openapi/conceptnet-utilities-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: conceptnet.io
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Apr 30 23:59:59 2027 GMT
  host: conceptnet.io
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
- cert_expires: Apr 30 23:59:59 2027 GMT
  host: api.conceptnet.io
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: ConceptNet Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for ConceptNet, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.2); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: ConceptNet
provider_slug: conceptnet
slug: conceptnet-domain-security
source_filename: conceptnet-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: conceptnet.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Apr 30 23:59:59 2027 GMT\n  hsts: false\n- host: api.conceptnet.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Apr 30 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: conceptnet.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/conceptnet/security/conceptnet-domain-security.yml
summary_line: TLSv1.2
tags:
- Knowledge Graph
- Natural Language Processing
- Semantic Web
- Common Sense
- Multilingual
- Word Embeddings
- Linked Data
- Open Data
---
