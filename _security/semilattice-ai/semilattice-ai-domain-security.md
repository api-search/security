---
api_specs:
- filename: semilattice-ai-context-api-openapi.yml
  format: yaml
  label: Semilattice Context API
  slug: semilattice-ai-context-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/semilattice-ai/openapi/semilattice-ai-context-api-openapi.yml
- filename: semilattice-ai-projects-api-openapi.yml
  format: yaml
  label: Semilattice Projects API
  slug: semilattice-ai-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/semilattice-ai/openapi/semilattice-ai-projects-api-openapi.yml
- filename: semilattice-ai-rounds-api-openapi.yml
  format: yaml
  label: Semilattice Rounds API
  slug: semilattice-ai-rounds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/semilattice-ai/openapi/semilattice-ai-rounds-api-openapi.yml
- filename: semilattice-ai-simulation-schema-api-openapi.yml
  format: yaml
  label: Semilattice Simulation Schema API
  slug: semilattice-ai-simulation-schema-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/semilattice-ai/openapi/semilattice-ai-simulation-schema-api-openapi.yml
- filename: semilattice-ai-simulations-api-openapi.yml
  format: yaml
  label: Semilattice Simulations API
  slug: semilattice-ai-simulations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/semilattice-ai/openapi/semilattice-ai-simulations-api-openapi.yml
- filename: semilattice-ai-user-models-api-openapi.yml
  format: yaml
  label: Semilattice User Models API
  slug: semilattice-ai-user-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/semilattice-ai/openapi/semilattice-ai-user-models-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "digicert.com; cansignhttpexchanges=yes"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  - 0 issue "ssl.com"
  - 0 issuewild "comodoca.com"
  - 0 issuewild "digicert.com; cansignhttpexchanges=yes"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: semilattice.ai
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - google
  - microsoft
hosts:
- cert_expires: Jun 29 00:10:13 2027 GMT
  host: semilattice.ai
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 19 12:55:08 2027 GMT
  host: docs.semilattice.ai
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
- cert_expires: Feb 24 23:59:59 2027 GMT
  host: api.semilattice.ai
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Semilattice Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Semilattice, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Semilattice
provider_slug: semilattice-ai
slug: semilattice-ai-domain-security
source_filename: semilattice-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: semilattice.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 29 00:10:13 2027 GMT\n  hsts: null\n- host: docs.semilattice.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 19 12:55:08 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.semilattice.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 24 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: semilattice.ai\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issue \"ssl.com\"\n  - 0 issuewild \"comodoca.com\"\n  - 0 issuewild\
  \ \"digicert.com; cansignhttpexchanges=yes\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - google\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/semilattice-ai/security/semilattice-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Artificial Intelligence
- Simulation
- Agents
- User Feedback
- Platform
---
