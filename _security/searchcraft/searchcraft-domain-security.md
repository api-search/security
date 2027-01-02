---
api_specs:
- filename: searchcraft-authentication-api-openapi.yml
  format: yaml
  label: Searchcraft Authentication API
  slug: searchcraft-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/searchcraft/openapi/searchcraft-authentication-api-openapi.yml
- filename: searchcraft-documents-api-openapi.yml
  format: yaml
  label: Searchcraft Documents API
  slug: searchcraft-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/searchcraft/openapi/searchcraft-documents-api-openapi.yml
- filename: searchcraft-federation-api-openapi.yml
  format: yaml
  label: Searchcraft Federation API
  slug: searchcraft-federation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/searchcraft/openapi/searchcraft-federation-api-openapi.yml
- filename: searchcraft-indexes-api-openapi.yml
  format: yaml
  label: Searchcraft Indexes API
  slug: searchcraft-indexes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/searchcraft/openapi/searchcraft-indexes-api-openapi.yml
- filename: searchcraft-measure-api-openapi.yml
  format: yaml
  label: Searchcraft Measure API
  slug: searchcraft-measure-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/searchcraft/openapi/searchcraft-measure-api-openapi.yml
- filename: searchcraft-search-api-openapi.yml
  format: yaml
  label: Searchcraft Search API
  slug: searchcraft-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/searchcraft/openapi/searchcraft-search-api-openapi.yml
- filename: searchcraft-stopwords-api-openapi.yml
  format: yaml
  label: Searchcraft Stopwords API
  slug: searchcraft-stopwords-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/searchcraft/openapi/searchcraft-stopwords-api-openapi.yml
- filename: searchcraft-synonyms-api-openapi.yml
  format: yaml
  label: Searchcraft Synonyms API
  slug: searchcraft-synonyms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/searchcraft/openapi/searchcraft-synonyms-api-openapi.yml
- filename: searchcraft-transactions-api-openapi.yml
  format: yaml
  label: Searchcraft Transactions API
  slug: searchcraft-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/searchcraft/openapi/searchcraft-transactions-api-openapi.yml
- filename: searchcraft-health-check-api-openapi.yml
  format: yaml
  label: Searchcraft Health Check API
  slug: searchcraft-health-check-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/searchcraft/openapi/searchcraft-health-check-api-openapi.yml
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
  domain: searchcraft.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: none
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 10 02:34:33 2027 GMT
  host: www.searchcraft.io
  hsts: true
  hsts_max_age: 31536000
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
- cert_expires: May 28 13:33:47 2027 GMT
  host: docs.searchcraft.io
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- host: your-cluster.searchcraft.io
  https: false
  https_record:
    present: false
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Searchcraft Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Searchcraft, probed live across 3 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Searchcraft
provider_slug: searchcraft
slug: searchcraft-domain-security
source_filename: searchcraft-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.searchcraft.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 10 02:34:33 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.searchcraft.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 28 13:33:47 2027 GMT\n  hsts: false\n- host: your-cluster.searchcraft.io\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: searchcraft.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: none\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/searchcraft/security/searchcraft-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Search
- Search as a Service
- Full-Text Search
- Indexing
- Developer Tools
---
