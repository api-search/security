---
api_specs:
- filename: osmosis-agent-api-openapi.yml
  format: yaml
  label: Osmosis Agent API
  slug: osmosis-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/osmosis/openapi/osmosis-agent-api-openapi.yml
- filename: osmosis-knowledge-api-openapi.yml
  format: yaml
  label: Osmosis Knowledge API
  slug: osmosis-knowledge-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/osmosis/openapi/osmosis-knowledge-api-openapi.yml
- filename: osmosis-osmosis-agent-improvement-api-api-openapi.yml
  format: yaml
  label: Osmosis Agent Improvement API
  slug: osmosis-osmosis-agent-improvement-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/osmosis/openapi/osmosis-osmosis-agent-improvement-api-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: false
  domain: osmosis.ai
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - apple
  - google
  - microsoft
  - slack
hosts:
- cert_expires: Feb 23 23:00:16 2027 GMT
  host: osmosis.ai
  hsts: true
  hsts_max_age: 31536000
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
- cert_expires: Jan 28 03:51:47 2027 GMT
  host: docs.osmosis.ai
  hsts: true
  hsts_max_age: 63072000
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
- cert_expires: Feb 14 05:11:18 2027 GMT
  host: api.osmosis.ai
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
name: Osmosis Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Osmosis, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Osmosis
provider_slug: osmosis
slug: osmosis-domain-security
source_filename: osmosis-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: osmosis.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 23 23:00:16 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.osmosis.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 28 03:51:47 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.osmosis.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 14 05:11:18 2027 GMT\n  hsts: null\ndomains:\n- domain: osmosis.ai\n  dnssec: true\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n\
  \  - apple\n  - google\n  - microsoft\n  - slack\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/osmosis/security/osmosis-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Artificial Intelligence
- Reinforcement Learning
- LLM
- Post-Training
- Model Training
- Agents
- Machine Learning
- Developer Tools
---
