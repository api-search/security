---
api_specs:
- filename: mytomorrows-legacy-graphql-proxy-api-openapi.yml
  format: yaml
  label: myTomorrows Legacy GraphQL Proxy API
  slug: mytomorrows-legacy-graphql-proxy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mytomorrows/openapi/mytomorrows-legacy-graphql-proxy-api-openapi.yml
- filename: mytomorrows-public-api-openapi.yml
  format: yaml
  label: myTomorrows Public API
  slug: mytomorrows-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mytomorrows/openapi/mytomorrows-public-api-openapi.yml
- filename: mytomorrows-system-api-openapi.yml
  format: yaml
  label: myTomorrows System API
  slug: mytomorrows-system-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mytomorrows/openapi/mytomorrows-system-api-openapi.yml
- filename: mytomorrows-anno-api-openapi.yml
  format: yaml
  label: myTomorrows Anno API
  slug: mytomorrows-anno-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mytomorrows/openapi/mytomorrows-anno-api-openapi.yml
- filename: mytomorrows-autocomplete-api-openapi.yml
  format: yaml
  label: myTomorrows Autocomplete API
  slug: mytomorrows-autocomplete-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mytomorrows/openapi/mytomorrows-autocomplete-api-openapi.yml
- filename: mytomorrows-docs-api-openapi.yml
  format: yaml
  label: myTomorrows Docs API
  slug: mytomorrows-docs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mytomorrows/openapi/mytomorrows-docs-api-openapi.yml
- filename: mytomorrows-document-api-openapi.yml
  format: yaml
  label: myTomorrows Document API
  slug: mytomorrows-document-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mytomorrows/openapi/mytomorrows-document-api-openapi.yml
- filename: mytomorrows-es-api-openapi.yml
  format: yaml
  label: myTomorrows Es API
  slug: mytomorrows-es-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mytomorrows/openapi/mytomorrows-es-api-openapi.yml
- filename: mytomorrows-llm-api-openapi.yml
  format: yaml
  label: myTomorrows Llm API
  slug: mytomorrows-llm-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mytomorrows/openapi/mytomorrows-llm-api-openapi.yml
- filename: mytomorrows-mdt-api-openapi.yml
  format: yaml
  label: myTomorrows Mdt API
  slug: mytomorrows-mdt-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mytomorrows/openapi/mytomorrows-mdt-api-openapi.yml
- filename: mytomorrows-search-api-openapi.yml
  format: yaml
  label: myTomorrows Search API
  slug: mytomorrows-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mytomorrows/openapi/mytomorrows-search-api-openapi.yml
- filename: mytomorrows-wrapper-api-openapi.yml
  format: yaml
  label: myTomorrows Wrapper API
  slug: mytomorrows-wrapper-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mytomorrows/openapi/mytomorrows-wrapper-api-openapi.yml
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
  domain: mytomorrows.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - atlassian
  - facebook
  - google
  - microsoft
hosts:
- cert_expires: Jun 24 01:20:20 2027 GMT
  host: mytomorrows.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jun 24 01:20:20 2027 GMT
  host: trialsearchai-beta.mytomorrows.com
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
- cert_expires: Jun  6 12:48:18 2027 GMT
  host: enterprise-search.mytomorrows.com
  hsts: null
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: myTomorrows Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for myTomorrows, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: myTomorrows
provider_slug: mytomorrows
slug: mytomorrows-domain-security
source_filename: mytomorrows-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: mytomorrows.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 24 01:20:20 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: trialsearchai-beta.mytomorrows.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 24 01:20:20 2027 GMT\n  hsts: false\n- host: enterprise-search.mytomorrows.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun  6 12:48:18 2027 GMT\n  hsts: null\ndomains:\n- domain: mytomorrows.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - atlassian\n  - facebook\n  - google\n  - microsoft\n\
  \  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/mytomorrows/security/mytomorrows-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Healthcare
- Clinical Trials
- Expanded Access
- Pharmaceuticals
- Patient Access
- Life Sciences
- Search
- Artificial Intelligence
---
