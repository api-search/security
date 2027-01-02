---
api_specs:
- filename: vespa-ai-query-api-openapi.yml
  format: yaml
  label: Vespa Query API
  slug: vespa-ai-query-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vespa-ai/openapi/vespa-ai-query-api-openapi.yml
- filename: vespa-ai-documents-api-openapi.yml
  format: yaml
  label: Vespa Documents API
  slug: vespa-ai-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vespa-ai/openapi/vespa-ai-documents-api-openapi.yml
- filename: vespa-ai-visit-api-openapi.yml
  format: yaml
  label: Vespa Visit API
  slug: vespa-ai-visit-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vespa-ai/openapi/vespa-ai-visit-api-openapi.yml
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
  domain: vespa.ai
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
  - microsoft
  - openai
  - slack
  - stripe
hosts:
- cert_expires: Mar  1 00:09:39 2027 GMT
  host: vespa.ai
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 12 23:59:59 2027 GMT
  host: docs.vespa.ai
  hsts: false
  https: true
  https_record:
    alpn:
    - h2
    - h3
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Vespa Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Vespa, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Vespa
provider_slug: vespa-ai
slug: vespa-ai-domain-security
source_filename: vespa-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: vespa.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  1 00:09:39 2027 GMT\n  hsts: null\n- host: docs.vespa.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    - h3\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 12 23:59:59 2027 GMT\n  hsts: false\ndomains:\n- domain: vespa.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - docusign\n  - microsoft\n  - openai\n  - slack\n  - stripe\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/vespa-ai/security/vespa-ai-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Artificial Intelligence
- Search
- Vector Search
- Big Data
- Machine Learning
- Semantic Search
- RAG
- Open Source
- Tensor
- Recommendations
---
