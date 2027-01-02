---
api_specs:
- filename: scite-ai-assistant-api-openapi.yml
  format: yaml
  label: Scite Assistant API
  slug: scite-ai-assistant-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scite-ai/openapi/scite-ai-assistant-api-openapi.yml
- filename: scite-ai-authors-api-openapi.yml
  format: yaml
  label: Scite Authors API
  slug: scite-ai-authors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scite-ai/openapi/scite-ai-authors-api-openapi.yml
- filename: scite-ai-collections-api-openapi.yml
  format: yaml
  label: Scite Collections API
  slug: scite-ai-collections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scite-ai/openapi/scite-ai-collections-api-openapi.yml
- filename: scite-ai-evidence-api-openapi.yml
  format: yaml
  label: Scite Evidence API
  slug: scite-ai-evidence-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scite-ai/openapi/scite-ai-evidence-api-openapi.yml
- filename: scite-ai-funders-api-openapi.yml
  format: yaml
  label: Scite Funders API
  slug: scite-ai-funders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scite-ai/openapi/scite-ai-funders-api-openapi.yml
- filename: scite-ai-journal-api-openapi.yml
  format: yaml
  label: Scite Journal API
  slug: scite-ai-journal-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scite-ai/openapi/scite-ai-journal-api-openapi.yml
- filename: scite-ai-paper-recommendations-api-openapi.yml
  format: yaml
  label: Scite Paper recommendations API
  slug: scite-ai-paper-recommendations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scite-ai/openapi/scite-ai-paper-recommendations-api-openapi.yml
- filename: scite-ai-papers-api-openapi.yml
  format: yaml
  label: Scite Papers API
  slug: scite-ai-papers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scite-ai/openapi/scite-ai-papers-api-openapi.yml
- filename: scite-ai-reference-check-api-openapi.yml
  format: yaml
  label: Scite Reference Check API
  slug: scite-ai-reference-check-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scite-ai/openapi/scite-ai-reference-check-api-openapi.yml
- filename: scite-ai-references-api-openapi.yml
  format: yaml
  label: Scite References API
  slug: scite-ai-references-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scite-ai/openapi/scite-ai-references-api-openapi.yml
- filename: scite-ai-search-api-openapi.yml
  format: yaml
  label: Scite Search API
  slug: scite-ai-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scite-ai/openapi/scite-ai-search-api-openapi.yml
- filename: scite-ai-smart-citation-graph-api-openapi.yml
  format: yaml
  label: Scite Smart Citation Graph API
  slug: scite-ai-smart-citation-graph-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scite-ai/openapi/scite-ai-smart-citation-graph-api-openapi.yml
- filename: scite-ai-tallies-api-openapi.yml
  format: yaml
  label: Scite Tallies API
  slug: scite-ai-tallies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scite-ai/openapi/scite-ai-tallies-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: scite.ai
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
hosts:
- cert_expires: Jan 31 23:59:59 2027 GMT
  host: scite.ai
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  6 21:32:06 2027 GMT
  host: docs.scite.ai
  hsts: true
  hsts_max_age: 63072000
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
- cert_expires: Apr 16 23:59:59 2027 GMT
  host: api.scite.ai
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Scite Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Scite, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Scite
provider_slug: scite-ai
slug: scite-ai-domain-security
source_filename: scite-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: scite.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 31 23:59:59 2027 GMT\n  hsts: null\n- host: docs.scite.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  6 21:32:06 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.scite.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 16 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: scite.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n\
  \    published: false\n"
source_yaml_url: https://artifacts.apis.io/scite-ai/security/scite-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Artificial Intelligence
- Research
- Literature
- Citations
- Analytics
- Platform
---
