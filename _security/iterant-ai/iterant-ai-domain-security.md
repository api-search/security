---
api_specs:
- filename: iterant-ai-public-brands-api-openapi.yml
  format: yaml
  label: 'Iterant Public: Brands API'
  slug: iterant-ai-public-brands-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/iterant-ai/openapi/iterant-ai-public-brands-api-openapi.yml
- filename: iterant-ai-public-linking-api-openapi.yml
  format: yaml
  label: 'Iterant Public: Linking API'
  slug: iterant-ai-public-linking-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/iterant-ai/openapi/iterant-ai-public-linking-api-openapi.yml
- filename: iterant-ai-public-opportunities-api-openapi.yml
  format: yaml
  label: 'Iterant Public: Opportunities API'
  slug: iterant-ai-public-opportunities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/iterant-ai/openapi/iterant-ai-public-opportunities-api-openapi.yml
- filename: iterant-ai-public-pages-api-openapi.yml
  format: yaml
  label: 'Iterant Public: Pages API'
  slug: iterant-ai-public-pages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/iterant-ai/openapi/iterant-ai-public-pages-api-openapi.yml
- filename: iterant-ai-public-reports-api-openapi.yml
  format: yaml
  label: 'Iterant Public: Reports API'
  slug: iterant-ai-public-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/iterant-ai/openapi/iterant-ai-public-reports-api-openapi.yml
- filename: iterant-ai-public-tasks-api-openapi.yml
  format: yaml
  label: 'Iterant Public: Tasks API'
  slug: iterant-ai-public-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/iterant-ai/openapi/iterant-ai-public-tasks-api-openapi.yml
- filename: iterant-ai-public-visibility-api-openapi.yml
  format: yaml
  label: 'Iterant Public: Visibility API'
  slug: iterant-ai-public-visibility-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/iterant-ai/openapi/iterant-ai-public-visibility-api-openapi.yml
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
  domain: iterant.ai
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 28 00:34:31 2027 GMT
  host: iterant.ai
  hsts: true
  hsts_max_age: 31104000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 17 21:02:02 2027 GMT
  host: api.iterant.ai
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
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Iterant Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Iterant, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Iterant
provider_slug: iterant-ai
slug: iterant-ai-domain-security
source_filename: iterant-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: iterant.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 28 00:34:31 2027 GMT\n  hsts: true\n  hsts_max_age: 31104000\n- host: api.iterant.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 17 21:02:02 2027 GMT\n  hsts: null\ndomains:\n- domain: iterant.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/iterant-ai/security/iterant-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Artificial Intelligence
- SEO
- Marketing
- Automation
- Amsterdam
- Company
---
