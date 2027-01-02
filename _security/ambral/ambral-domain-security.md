---
api_specs:
- filename: ambral-inference-api-openapi.yml
  format: yaml
  label: Ambral Inference API
  slug: ambral-inference-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ambral/openapi/ambral-inference-api-openapi.yml
- filename: ambral-messages-api-openapi.yml
  format: yaml
  label: Ambral Messages API
  slug: ambral-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ambral/openapi/ambral-messages-api-openapi.yml
- filename: ambral-runs-api-openapi.yml
  format: yaml
  label: Ambral Runs API
  slug: ambral-runs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ambral/openapi/ambral-runs-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-09'
    published: false
  dnssec: false
  domain: ambral.com
  spf: true
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-09'
    published: false
  dnssec: false
  domain: ambral.ai
  spf: true
hosts:
- cert_expires: Feb  8 12:26:31 2027 GMT
  host: www.ambral.com
  hsts: false
  https: true
  tls_version: TLSv1.3
- cert_expires: Feb 15 02:06:35 2027 GMT
  host: docs.ambral.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
- cert_expires: Jan 16 17:45:50 2027 GMT
  host: api.ambral.ai
  hsts: null
  https: true
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Ambral Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Ambral, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Ambral
provider_slug: ambral
slug: ambral-domain-security
source_filename: ambral-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-09'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.ambral.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  8 12:26:31 2027 GMT\n  hsts: false\n- host: docs.ambral.ai\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 15 02:06:35 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.ambral.ai\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 16 17:45:50 2027 GMT\n  hsts: null\ndomains:\n- domain: ambral.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-09'\n    published: false\n- domain: ambral.ai\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-09'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/ambral/security/ambral-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Artificial Intelligence
- LLM Gateway
- Inference
- Model Routing
- Evaluation
- Prompt Optimization
- AI Agents
---
