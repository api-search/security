---
api_specs:
- filename: dotsy-ai-account-api-openapi.yml
  format: yaml
  label: dotsy Account API
  slug: dotsy-ai-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dotsy-ai/openapi/dotsy-ai-account-api-openapi.yml
- filename: dotsy-ai-assets-api-openapi.yml
  format: yaml
  label: dotsy Assets API
  slug: dotsy-ai-assets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dotsy-ai/openapi/dotsy-ai-assets-api-openapi.yml
- filename: dotsy-ai-brief-api-openapi.yml
  format: yaml
  label: dotsy Brief API
  slug: dotsy-ai-brief-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dotsy-ai/openapi/dotsy-ai-brief-api-openapi.yml
- filename: dotsy-ai-collections-api-openapi.yml
  format: yaml
  label: dotsy Collections API
  slug: dotsy-ai-collections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dotsy-ai/openapi/dotsy-ai-collections-api-openapi.yml
- filename: dotsy-ai-content-api-openapi.yml
  format: yaml
  label: dotsy Content API
  slug: dotsy-ai-content-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dotsy-ai/openapi/dotsy-ai-content-api-openapi.yml
- filename: dotsy-ai-domains-api-openapi.yml
  format: yaml
  label: dotsy Domains API
  slug: dotsy-ai-domains-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dotsy-ai/openapi/dotsy-ai-domains-api-openapi.yml
- filename: dotsy-ai-draft-publish-api-openapi.yml
  format: yaml
  label: dotsy Draft & publish API
  slug: dotsy-ai-draft-publish-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dotsy-ai/openapi/dotsy-ai-draft-publish-api-openapi.yml
- filename: dotsy-ai-forms-api-openapi.yml
  format: yaml
  label: dotsy Forms API
  slug: dotsy-ai-forms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dotsy-ai/openapi/dotsy-ai-forms-api-openapi.yml
- filename: dotsy-ai-guest-api-openapi.yml
  format: yaml
  label: dotsy Guest API
  slug: dotsy-ai-guest-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dotsy-ai/openapi/dotsy-ai-guest-api-openapi.yml
- filename: dotsy-ai-import-api-openapi.yml
  format: yaml
  label: dotsy Import API
  slug: dotsy-ai-import-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dotsy-ai/openapi/dotsy-ai-import-api-openapi.yml
- filename: dotsy-ai-jobs-api-openapi.yml
  format: yaml
  label: dotsy Jobs API
  slug: dotsy-ai-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dotsy-ai/openapi/dotsy-ai-jobs-api-openapi.yml
- filename: dotsy-ai-members-api-openapi.yml
  format: yaml
  label: dotsy Members API
  slug: dotsy-ai-members-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dotsy-ai/openapi/dotsy-ai-members-api-openapi.yml
- filename: dotsy-ai-pages-api-openapi.yml
  format: yaml
  label: dotsy Pages API
  slug: dotsy-ai-pages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dotsy-ai/openapi/dotsy-ai-pages-api-openapi.yml
- filename: dotsy-ai-routes-api-openapi.yml
  format: yaml
  label: dotsy Routes API
  slug: dotsy-ai-routes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dotsy-ai/openapi/dotsy-ai-routes-api-openapi.yml
- filename: dotsy-ai-sites-api-openapi.yml
  format: yaml
  label: dotsy Sites API
  slug: dotsy-ai-sites-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dotsy-ai/openapi/dotsy-ai-sites-api-openapi.yml
- filename: dotsy-ai-support-api-openapi.yml
  format: yaml
  label: dotsy Support API
  slug: dotsy-ai-support-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dotsy-ai/openapi/dotsy-ai-support-api-openapi.yml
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
  domain: dotsy.ai
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 28 17:15:30 2027 GMT
  host: dotsy.ai
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 27 16:13:59 2027 GMT
  host: api.dotsy.ai
  hsts: false
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: dotsy Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for dotsy, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: dotsy
provider_slug: dotsy-ai
slug: dotsy-ai-domain-security
source_filename: dotsy-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: dotsy.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 28 17:15:30 2027 GMT\n  hsts: false\n- host: api.dotsy.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 27 16:13:59 2027 GMT\n  hsts: false\ndomains:\n- domain: dotsy.ai\n  dnssec: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/dotsy-ai/security/dotsy-ai-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Artificial Intelligence
- Website Builder
- No-Code
- Free
---
