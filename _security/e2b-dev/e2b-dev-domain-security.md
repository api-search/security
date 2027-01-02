---
api_specs:
- filename: e2b-dev-events-api-openapi.yml
  format: yaml
  label: E2B Events API
  slug: e2b-dev-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/e2b-dev/openapi/e2b-dev-events-api-openapi.yml
- filename: e2b-dev-sandboxes-api-openapi.yml
  format: yaml
  label: E2B Sandboxes API
  slug: e2b-dev-sandboxes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/e2b-dev/openapi/e2b-dev-sandboxes-api-openapi.yml
- filename: e2b-dev-tags-api-openapi.yml
  format: yaml
  label: E2B Tags API
  slug: e2b-dev-tags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/e2b-dev/openapi/e2b-dev-tags-api-openapi.yml
- filename: e2b-dev-templates-api-openapi.yml
  format: yaml
  label: E2B Templates API
  slug: e2b-dev-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/e2b-dev/openapi/e2b-dev-templates-api-openapi.yml
- filename: e2b-dev-volumes-api-openapi.yml
  format: yaml
  label: E2B Volumes API
  slug: e2b-dev-volumes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/e2b-dev/openapi/e2b-dev-volumes-api-openapi.yml
- filename: e2b-dev-webhooks-api-openapi.yml
  format: yaml
  label: E2B Webhooks API
  slug: e2b-dev-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/e2b-dev/openapi/e2b-dev-webhooks-api-openapi.yml
- filename: e2b-dev-e2b-sandbox-events-and-webhooks-api-api-openapi.yml
  format: yaml
  label: E2B Sandbox Events And Webhooks API
  slug: e2b-dev-e2b-sandbox-events-and-webhooks-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/e2b-dev/openapi/e2b-dev-e2b-sandbox-events-and-webhooks-api-api-openapi.yml
- filename: e2b-dev-envd-api-openapi.yml
  format: yaml
  label: E2B Envd API
  slug: e2b-dev-envd-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/e2b-dev/openapi/e2b-dev-envd-api-openapi.yml
- filename: e2b-dev-filesystem-api-openapi.yml
  format: yaml
  label: E2B Filesystem API
  slug: e2b-dev-filesystem-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/e2b-dev/openapi/e2b-dev-filesystem-api-openapi.yml
- filename: e2b-dev-process-api-openapi.yml
  format: yaml
  label: E2B Process API
  slug: e2b-dev-process-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/e2b-dev/openapi/e2b-dev-process-api-openapi.yml
- filename: e2b-dev-secrets-api-openapi.yml
  format: yaml
  label: E2B Secrets API
  slug: e2b-dev-secrets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/e2b-dev/openapi/e2b-dev-secrets-api-openapi.yml
- filename: e2b-dev-teams-api-openapi.yml
  format: yaml
  label: E2B Teams API
  slug: e2b-dev-teams-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/e2b-dev/openapi/e2b-dev-teams-api-openapi.yml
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
  domain: e2b.dev
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - google
  - microsoft
  - notion
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: false
  domain: e2b.app
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Mar  3 10:46:38 2027 GMT
  host: www.e2b.dev
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 28 05:17:55 2027 GMT
  host: e2b.dev
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 22 18:18:05 2027 GMT
  host: api.e2b.app
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: E2B Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for E2B, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: E2B
provider_slug: e2b-dev
slug: e2b-dev-domain-security
source_filename: e2b-dev-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.e2b.dev\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  3 10:46:38 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: e2b.dev\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 28 05:17:55 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.e2b.app\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 22 18:18:05 2027 GMT\n  hsts: null\ndomains:\n- domain: e2b.dev\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - apple\n  - google\n  - microsoft\n  - notion\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published:\
  \ false\n- domain: e2b.app\n  dnssec: true\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/e2b-dev/security/e2b-dev-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Artificial Intelligence
- Agents
- Code Execution
- Code Interpreter
- Sandbox
- Firecracker
- MicroVM
- Computer Use
- Desktop Sandbox
- Templates
- MCP
- Open Source
---
