---
api_specs:
- filename: gradient-labs-actions-tools-api-openapi.yml
  format: yaml
  label: Gradient Labs Actions & Tools API
  slug: gradient-labs-actions-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gradient-labs/openapi/gradient-labs-actions-tools-api-openapi.yml
- filename: gradient-labs-conversations-api-openapi.yml
  format: yaml
  label: Gradient Labs Conversations API
  slug: gradient-labs-conversations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gradient-labs/openapi/gradient-labs-conversations-api-openapi.yml
- filename: gradient-labs-hand-off-api-openapi.yml
  format: yaml
  label: Gradient Labs Hand-off API
  slug: gradient-labs-hand-off-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gradient-labs/openapi/gradient-labs-hand-off-api-openapi.yml
- filename: gradient-labs-knowledge-api-openapi.yml
  format: yaml
  label: Gradient Labs Knowledge API
  slug: gradient-labs-knowledge-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gradient-labs/openapi/gradient-labs-knowledge-api-openapi.yml
- filename: gradient-labs-messages-api-openapi.yml
  format: yaml
  label: Gradient Labs Messages API
  slug: gradient-labs-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gradient-labs/openapi/gradient-labs-messages-api-openapi.yml
- filename: gradient-labs-gradient-labs-api-api-openapi.yml
  format: yaml
  label: Gradient Labs Gradient Labs API
  slug: gradient-labs-gradient-labs-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gradient-labs/openapi/gradient-labs-gradient-labs-api-api-openapi.yml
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
  domain: gradient-labs.ai
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - apple
  - google
  - microsoft
hosts:
- cert_expires: Feb  1 23:59:59 2027 GMT
  host: www.gradient-labs.ai
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  1 03:14:11 2027 GMT
  host: api-docs.gradient-labs.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  2 14:26:52 2027 GMT
  host: api.gradient-labs.ai
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Gradient Labs Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Gradient Labs, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Gradient Labs
provider_slug: gradient-labs
slug: gradient-labs-domain-security
source_filename: gradient-labs-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.gradient-labs.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  1 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api-docs.gradient-labs.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  1 03:14:11 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.gradient-labs.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  2 14:26:52 2027 GMT\n  hsts: null\ndomains:\n- domain: gradient-labs.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - apple\n  - google\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n\
  \    published: false\n"
source_yaml_url: https://artifacts.apis.io/gradient-labs/security/gradient-labs-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Artificial Intelligence
- Customer Service
- AI Agents
- Conversations
- Financial Services
- Regulated
---
