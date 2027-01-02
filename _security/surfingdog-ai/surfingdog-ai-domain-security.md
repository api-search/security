---
api_specs:
- filename: surfingdog-ai-census-api-openapi.yml
  format: yaml
  label: surfingdog-ai Census API
  slug: surfingdog-ai-census-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/surfingdog-ai/openapi/surfingdog-ai-census-api-openapi.yml
- filename: surfingdog-ai-directory-api-openapi.yml
  format: yaml
  label: surfingdog-ai Directory API
  slug: surfingdog-ai-directory-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/surfingdog-ai/openapi/surfingdog-ai-directory-api-openapi.yml
- filename: surfingdog-ai-integrations-api-openapi.yml
  format: yaml
  label: surfingdog-ai Integrations API
  slug: surfingdog-ai-integrations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/surfingdog-ai/openapi/surfingdog-ai-integrations-api-openapi.yml
- filename: surfingdog-ai-keys-api-openapi.yml
  format: yaml
  label: surfingdog-ai Keys API
  slug: surfingdog-ai-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/surfingdog-ai/openapi/surfingdog-ai-keys-api-openapi.yml
- filename: surfingdog-ai-owner-api-openapi.yml
  format: yaml
  label: surfingdog-ai Owner API
  slug: surfingdog-ai-owner-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/surfingdog-ai/openapi/surfingdog-ai-owner-api-openapi.yml
- filename: surfingdog-ai-owners-api-openapi.yml
  format: yaml
  label: surfingdog-ai Owners API
  slug: surfingdog-ai-owners-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/surfingdog-ai/openapi/surfingdog-ai-owners-api-openapi.yml
- filename: surfingdog-ai-products-api-openapi.yml
  format: yaml
  label: surfingdog-ai Products API
  slug: surfingdog-ai-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/surfingdog-ai/openapi/surfingdog-ai-products-api-openapi.yml
- filename: surfingdog-ai-public-api-openapi.yml
  format: yaml
  label: surfingdog-ai Public API
  slug: surfingdog-ai-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/surfingdog-ai/openapi/surfingdog-ai-public-api-openapi.yml
- filename: surfingdog-ai-reports-api-openapi.yml
  format: yaml
  label: surfingdog-ai Reports API
  slug: surfingdog-ai-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/surfingdog-ai/openapi/surfingdog-ai-reports-api-openapi.yml
- filename: surfingdog-ai-rules-api-openapi.yml
  format: yaml
  label: surfingdog-ai Rules API
  slug: surfingdog-ai-rules-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/surfingdog-ai/openapi/surfingdog-ai-rules-api-openapi.yml
- filename: surfingdog-ai-score-api-openapi.yml
  format: yaml
  label: surfingdog-ai Score API
  slug: surfingdog-ai-score-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/surfingdog-ai/openapi/surfingdog-ai-score-api-openapi.yml
- filename: surfingdog-ai-setup-api-openapi.yml
  format: yaml
  label: surfingdog-ai Setup API
  slug: surfingdog-ai-setup-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/surfingdog-ai/openapi/surfingdog-ai-setup-api-openapi.yml
- filename: surfingdog-ai-stays-api-openapi.yml
  format: yaml
  label: surfingdog-ai Stays API
  slug: surfingdog-ai-stays-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/surfingdog-ai/openapi/surfingdog-ai-stays-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: surfingdog.ai
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 20 12:46:44 2027 GMT
  host: surfingdog.ai
  hsts: true
  hsts_max_age: 300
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
- cert_expires: Jan 19 15:03:58 2027 GMT
  host: inbox.surfingdog.ai
  hsts: true
  hsts_max_age: 15552000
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
- cert_expires: Jan 19 15:03:58 2027 GMT
  host: network.surfingdog.ai
  hsts: true
  hsts_max_age: 300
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
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: surfingdog-ai Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for surfingdog-ai, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: surfingdog-ai
provider_slug: surfingdog-ai
slug: surfingdog-ai-domain-security
source_filename: surfingdog-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: surfingdog.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 20 12:46:44 2027 GMT\n  hsts: true\n  hsts_max_age: 300\n- host: inbox.surfingdog.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 19 15:03:58 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\n- host: network.surfingdog.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 19 15:03:58 2027 GMT\n  hsts: true\n  hsts_max_age: 300\ndomains:\n- domain: surfingdog.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n\
  \  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/surfingdog-ai/security/surfingdog-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Artificial Intelligence
- Directory
- Inbox
---
