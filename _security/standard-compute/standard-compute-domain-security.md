---
api_specs:
- filename: standard-compute-completions-api-openapi.yml
  format: yaml
  label: Standard Compute Completions API
  slug: standard-compute-completions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/standard-compute/openapi/standard-compute-completions-api-openapi.yml
- filename: standard-compute-healthz-api-openapi.yml
  format: yaml
  label: Standard Compute Healthz API
  slug: standard-compute-healthz-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/standard-compute/openapi/standard-compute-healthz-api-openapi.yml
- filename: standard-compute-install-ps1-api-openapi.yml
  format: yaml
  label: Standard Compute Install.ps1 API
  slug: standard-compute-install-ps1-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/standard-compute/openapi/standard-compute-install-ps1-api-openapi.yml
- filename: standard-compute-install-sh-api-openapi.yml
  format: yaml
  label: Standard Compute Install.sh API
  slug: standard-compute-install-sh-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/standard-compute/openapi/standard-compute-install-sh-api-openapi.yml
- filename: standard-compute-messages-api-openapi.yml
  format: yaml
  label: Standard Compute Messages API
  slug: standard-compute-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/standard-compute/openapi/standard-compute-messages-api-openapi.yml
- filename: standard-compute-models-api-openapi.yml
  format: yaml
  label: Standard Compute Models API
  slug: standard-compute-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/standard-compute/openapi/standard-compute-models-api-openapi.yml
- filename: standard-compute-responses-api-openapi.yml
  format: yaml
  label: Standard Compute Responses API
  slug: standard-compute-responses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/standard-compute/openapi/standard-compute-responses-api-openapi.yml
- filename: standard-compute-chat-completions-api-openapi.yml
  format: yaml
  label: Standard Compute Chat Completions API
  slug: standard-compute-chat-completions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/standard-compute/openapi/standard-compute-chat-completions-api-openapi.yml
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
  domain: standardcompute.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: stdcmpt.com
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  7 12:28:35 2027 GMT
  host: www.standardcompute.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  7 12:28:35 2027 GMT
  host: standardcompute.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  7 20:12:08 2027 GMT
  host: api.stdcmpt.com
  hsts: null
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
name: Standard Compute Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Standard Compute, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Standard Compute
provider_slug: standard-compute
slug: standard-compute-domain-security
source_filename: standard-compute-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.standardcompute.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  7 12:28:35 2027 GMT\n  hsts: false\n- host: standardcompute.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  7 12:28:35 2027 GMT\n  hsts: false\n- host: api.stdcmpt.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  7 20:12:08 2027 GMT\n  hsts: null\ndomains:\n- domain: standardcompute.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked:\
  \ '2026-12-17'\n    published: false\n- domain: stdcmpt.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/standard-compute/security/standard-compute-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- LLM API
- Flat-rate
- Subscription
- AI Agents
- Inference
- Model Routing
- AI Gateway
- Developer Tools
- Coding Agents
- OpenAI-Compatible
---
