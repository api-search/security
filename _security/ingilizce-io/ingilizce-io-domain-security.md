---
api_specs:
- filename: ingilizce-io-ask-api-openapi.yml
  format: yaml
  label: ingilizce.io Ask API
  slug: ingilizce-io-ask-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ingilizce-io/openapi/ingilizce-io-ask-api-openapi.yml
- filename: ingilizce-io-atlas-json-api-openapi.yml
  format: yaml
  label: ingilizce.io Atlas.json API
  slug: ingilizce-io-atlas-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ingilizce-io/openapi/ingilizce-io-atlas-json-api-openapi.yml
- filename: ingilizce-io-captains-api-openapi.yml
  format: yaml
  label: ingilizce.io Captains API
  slug: ingilizce-io-captains-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ingilizce-io/openapi/ingilizce-io-captains-api-openapi.yml
- filename: ingilizce-io-catalog-json-api-openapi.yml
  format: yaml
  label: ingilizce.io Catalog.json API
  slug: ingilizce-io-catalog-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ingilizce-io/openapi/ingilizce-io-catalog-json-api-openapi.yml
- filename: ingilizce-io-collocations-json-api-openapi.yml
  format: yaml
  label: ingilizce.io Collocations.json API
  slug: ingilizce-io-collocations-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ingilizce-io/openapi/ingilizce-io-collocations-json-api-openapi.yml
- filename: ingilizce-io-comparisons-api-openapi.yml
  format: yaml
  label: ingilizce.io Comparisons API
  slug: ingilizce-io-comparisons-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ingilizce-io/openapi/ingilizce-io-comparisons-api-openapi.yml
- filename: ingilizce-io-daily-5-stars-json-api-openapi.yml
  format: yaml
  label: ingilizce.io Daily 5 Stars.json API
  slug: ingilizce-io-daily-5-stars-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ingilizce-io/openapi/ingilizce-io-daily-5-stars-json-api-openapi.yml
- filename: ingilizce-io-graph-json-api-openapi.yml
  format: yaml
  label: ingilizce.io Graph.json API
  slug: ingilizce-io-graph-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ingilizce-io/openapi/ingilizce-io-graph-json-api-openapi.yml
- filename: ingilizce-io-levels-api-openapi.yml
  format: yaml
  label: ingilizce.io Levels API
  slug: ingilizce-io-levels-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ingilizce-io/openapi/ingilizce-io-levels-api-openapi.yml
- filename: ingilizce-io-lighthouse-exam-a1-json-api-openapi.yml
  format: yaml
  label: ingilizce.io Lighthouse Exam A1.json API
  slug: ingilizce-io-lighthouse-exam-a1-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ingilizce-io/openapi/ingilizce-io-lighthouse-exam-a1-json-api-openapi.yml
- filename: ingilizce-io-search-index-json-api-openapi.yml
  format: yaml
  label: ingilizce.io Search Index.json API
  slug: ingilizce-io-search-index-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ingilizce-io/openapi/ingilizce-io-search-index-json-api-openapi.yml
- filename: ingilizce-io-topics-api-openapi.yml
  format: yaml
  label: ingilizce.io Topics API
  slug: ingilizce-io-topics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ingilizce-io/openapi/ingilizce-io-topics-api-openapi.yml
- filename: ingilizce-io-word-api-openapi.yml
  format: yaml
  label: ingilizce.io Word API
  slug: ingilizce-io-word-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ingilizce-io/openapi/ingilizce-io-word-api-openapi.yml
- filename: ingilizce-io-words-api-openapi.yml
  format: yaml
  label: ingilizce.io Words API
  slug: ingilizce-io-words-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ingilizce-io/openapi/ingilizce-io-words-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-25'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: ingilizce.io
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: May 14 23:59:59 2027 GMT
  host: ingilizce.io
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: ingilizce.io Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for ingilizce.io, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: ingilizce.io
provider_slug: ingilizce-io
slug: ingilizce-io-domain-security
source_filename: ingilizce-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: ingilizce.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 14 23:59:59 2027 GMT\n  hsts: false\ndomains:\n- domain: ingilizce.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-25'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/ingilizce-io/security/ingilizce-io-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Education
- Language Learning
- Vocabulary
- English
- Turkish
- MCP
- Video
---
