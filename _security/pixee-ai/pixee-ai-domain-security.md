---
api_specs:
- filename: pixee-ai-findings-api-openapi.yml
  format: yaml
  label: Pixee Findings API
  slug: pixee-ai-findings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pixee-ai/openapi/pixee-ai-findings-api-openapi.yml
- filename: pixee-ai-fixes-api-openapi.yml
  format: yaml
  label: Pixee Fixes API
  slug: pixee-ai-fixes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pixee-ai/openapi/pixee-ai-fixes-api-openapi.yml
- filename: pixee-ai-repositories-api-openapi.yml
  format: yaml
  label: Pixee Repositories API
  slug: pixee-ai-repositories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pixee-ai/openapi/pixee-ai-repositories-api-openapi.yml
- filename: pixee-ai-scans-api-openapi.yml
  format: yaml
  label: Pixee Scans API
  slug: pixee-ai-scans-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pixee-ai/openapi/pixee-ai-scans-api-openapi.yml
- filename: pixee-ai-webhooks-api-openapi.yml
  format: yaml
  label: Pixee Webhooks API
  slug: pixee-ai-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pixee-ai/openapi/pixee-ai-webhooks-api-openapi.yml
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
  domain: pixee.ai
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - google
  - openai
hosts:
- cert_expires: Jan 27 15:24:16 2027 GMT
  host: www.pixee.ai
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
- cert_expires: Jan 18 03:31:17 2027 GMT
  host: docs.pixee.ai
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- host: app.pixee.ai
  https: false
  https_record:
    present: false
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Pixee Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Pixee, probed live across 3 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Pixee
provider_slug: pixee-ai
slug: pixee-ai-domain-security
source_filename: pixee-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.pixee.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 27 15:24:16 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.pixee.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 18 03:31:17 2027 GMT\n  hsts: false\n- host: app.pixee.ai\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: pixee.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - google\n  - openai\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/pixee-ai/security/pixee-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Security
- Application Security
- AppSec
- Vulnerability-Remediation
- Static Analysis
- SARIF
- Code Security
- Artificial Intelligence
- Developer Tools
---
