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
- caa:
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "pki.goog; cansignhttpexchanges=yes"
  - 0 issuewild "ssl.com"
  - 0 issue "amazon.com"
  - 0 issue "comodoca.com"
  - 0 issue "digicert.com; cansignhttpexchanges=yes"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-11-24'
    published: false
  dnssec: false
  domain: semilattice.ai
  spf: true
hosts:
- cert_expires: Jan 26 23:59:59 2027 GMT
  host: semilattice.ai
  hsts: null
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Semilattice Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Semilattice, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Semilattice
provider_slug: semilattice-ai
slug: semilattice-ai-domain-security
source_filename: semilattice-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: semilattice.ai\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 26 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: semilattice.ai\n  dnssec: false\n  caa:\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issuewild \"ssl.com\"\n  - 0 issue \"amazon.com\"\n  - 0 issue \"comodoca.com\"\n  - 0 issue \"digicert.com; cansignhttpexchanges=yes\"\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-11-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/semilattice-ai/security/semilattice-ai-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Artificial Intelligence
- Simulation
- Agents
- User Feedback
- Platform
---
