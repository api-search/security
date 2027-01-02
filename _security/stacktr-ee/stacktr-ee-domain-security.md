---
api_specs:
- filename: stacktr-ee-agent-feedback-api-openapi.yml
  format: yaml
  label: Stacktree Agent feedback API
  slug: stacktr-ee-agent-feedback-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stacktr-ee/openapi/stacktr-ee-agent-feedback-api-openapi.yml
- filename: stacktr-ee-api-keys-api-openapi.yml
  format: yaml
  label: Stacktree API keys API
  slug: stacktr-ee-api-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stacktr-ee/openapi/stacktr-ee-api-keys-api-openapi.yml
- filename: stacktr-ee-client-spaces-api-openapi.yml
  format: yaml
  label: Stacktree Client spaces API
  slug: stacktr-ee-client-spaces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stacktr-ee/openapi/stacktr-ee-client-spaces-api-openapi.yml
- filename: stacktr-ee-custom-domains-api-openapi.yml
  format: yaml
  label: Stacktree Custom domains API
  slug: stacktr-ee-custom-domains-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stacktr-ee/openapi/stacktr-ee-custom-domains-api-openapi.yml
- filename: stacktr-ee-feedback-api-openapi.yml
  format: yaml
  label: Stacktree Feedback API
  slug: stacktr-ee-feedback-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stacktr-ee/openapi/stacktr-ee-feedback-api-openapi.yml
- filename: stacktr-ee-mcp-api-openapi.yml
  format: yaml
  label: Stacktree MCP API
  slug: stacktr-ee-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stacktr-ee/openapi/stacktr-ee-mcp-api-openapi.yml
- filename: stacktr-ee-oauth-api-openapi.yml
  format: yaml
  label: Stacktree OAuth API
  slug: stacktr-ee-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stacktr-ee/openapi/stacktr-ee-oauth-api-openapi.yml
- filename: stacktr-ee-provision-api-openapi.yml
  format: yaml
  label: Stacktree Provision API
  slug: stacktr-ee-provision-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stacktr-ee/openapi/stacktr-ee-provision-api-openapi.yml
- filename: stacktr-ee-share-tokens-api-openapi.yml
  format: yaml
  label: Stacktree Share tokens API
  slug: stacktr-ee-share-tokens-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stacktr-ee/openapi/stacktr-ee-share-tokens-api-openapi.yml
- filename: stacktr-ee-sign-off-api-openapi.yml
  format: yaml
  label: Stacktree Sign Off API
  slug: stacktr-ee-sign-off-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stacktr-ee/openapi/stacktr-ee-sign-off-api-openapi.yml
- filename: stacktr-ee-sites-api-openapi.yml
  format: yaml
  label: Stacktree Sites API
  slug: stacktr-ee-sites-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stacktr-ee/openapi/stacktr-ee-sites-api-openapi.yml
- filename: stacktr-ee-webhooks-api-openapi.yml
  format: yaml
  label: Stacktree Webhooks API
  slug: stacktr-ee-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stacktr-ee/openapi/stacktr-ee-webhooks-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: stacktr.ee
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 20 09:43:50 2027 GMT
  host: stacktr.ee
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
- cert_expires: Feb  2 02:39:47 2027 GMT
  host: api.stacktr.ee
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
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Stacktree Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Stacktree, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: Stacktree
provider_slug: stacktr-ee
slug: stacktr-ee-domain-security
source_filename: stacktr-ee-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: stacktr.ee\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 20 09:43:50 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\n- host: api.stacktr.ee\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  2 02:39:47 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\ndomains:\n- domain: stacktr.ee\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/stacktr-ee/security/stacktr-ee-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Artificial Intelligence
- Publishing
- HTML
- Automation
- Cloud
---
