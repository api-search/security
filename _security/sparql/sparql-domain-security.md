---
api_specs:
- filename: sparql-query-api-openapi.yml
  format: yaml
  label: SPARQL Query API
  slug: sparql-query-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sparql/openapi/sparql-query-api-openapi.yml
- filename: sparql-sparql-api-openapi.yml
  format: yaml
  label: SPARQL API
  slug: sparql-sparql-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sparql/openapi/sparql-sparql-api-openapi.yml
- filename: sparql-sparql-graph-api-openapi.yml
  format: yaml
  label: SPARQL Graph API
  slug: sparql-sparql-graph-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sparql/openapi/sparql-sparql-graph-api-openapi.yml
- filename: sparql-sparql-update-api-openapi.yml
  format: yaml
  label: SPARQL Update API
  slug: sparql-sparql-update-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sparql/openapi/sparql-sparql-update-api-openapi.yml
- filename: sparql-update-api-openapi.yml
  format: yaml
  label: SPARQL Update API
  slug: sparql-update-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sparql/openapi/sparql-update-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issuewild "ssl.com"
  - 0 iodef "mailto:sysreq@w3.org"
  - 0 issue "amazon.com"
  - 0 issue "comodoca.com"
  - 0 issue "digicert.com; cansignhttpexchanges=yes"
  - 0 issue "letsencrypt.org"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: w3.org
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - google
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: dbpedia.org
  mta_sts: false
  mx: 2
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb  2 05:48:26 2027 GMT
  host: www.w3.org
  hsts: true
  hsts_max_age: 15552000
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
- cert_expires: Jan 27 02:41:24 2027 GMT
  host: dbpedia.org
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: SPARQL Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for SPARQL, probed live across 2 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: SPARQL
provider_slug: sparql
slug: sparql-domain-security
source_filename: sparql-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.w3.org\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  2 05:48:26 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\n- host: dbpedia.org\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 27 02:41:24 2027 GMT\n  hsts: null\ndomains:\n- domain: w3.org\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issuewild \"ssl.com\"\n  - 0 iodef \"mailto:sysreq@w3.org\"\n  - 0 issue \"amazon.com\"\n  - 0 issue \"comodoca.com\"\n  - 0 issue \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issue \"letsencrypt.org\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n \
  \ dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: dbpedia.org\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/sparql/security/sparql-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Linked Data
- Query Language
- RDF
- Semantic Web
- SPARQL
- W3C
---
