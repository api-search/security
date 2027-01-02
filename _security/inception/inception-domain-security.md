---
api_specs:
- filename: inception-edit-api-openapi.yml
  format: yaml
  label: Inception Edit API
  slug: inception-edit-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/inception/openapi/inception-edit-api-openapi.yml
- filename: inception-fim-api-openapi.yml
  format: yaml
  label: Inception FIM API
  slug: inception-fim-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/inception/openapi/inception-fim-api-openapi.yml
- filename: inception-models-api-openapi.yml
  format: yaml
  label: Inception Models API
  slug: inception-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/inception/openapi/inception-models-api-openapi.yml
- filename: inception-decisions-api-openapi.yml
  format: yaml
  label: Inception Decisions API
  slug: inception-decisions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/inception/openapi/inception-decisions-api-openapi.yml
- filename: inception-chat-completions-api-openapi.yml
  format: yaml
  label: Inception Chat Completions API
  slug: inception-chat-completions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/inception/openapi/inception-chat-completions-api-openapi.yml
description: ''
domains:
- caa:
  - 0 issue "digicert.com; cansignhttpexchanges=yes"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  - 0 issue "ssl.com"
  - 0 issuewild "comodoca.com"
  - 0 issuewild "digicert.com; cansignhttpexchanges=yes"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-13'
    published: false
  dnssec: true
  domain: inceptionlabs.ai
  spf: true
hosts:
- cert_expires: Feb 16 23:59:59 2027 GMT
  host: inceptionlabs.ai
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
- cert_expires: Jan 27 17:02:03 2027 GMT
  host: docs.inceptionlabs.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
- cert_expires: Mar 13 23:59:59 2027 GMT
  host: api.inceptionlabs.ai
  hsts: null
  https: true
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Inception Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Inception, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: Inception
provider_slug: inception
slug: inception-domain-security
source_filename: inception-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-13'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: inceptionlabs.ai\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 16 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.inceptionlabs.ai\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 27 17:02:03 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.inceptionlabs.ai\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 13 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: inceptionlabs.ai\n  dnssec: true\n  caa:\n  - 0 issue \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issue \"ssl.com\"\n  - 0 issuewild \"comodoca.com\"\n  - 0 issuewild \"digicert.com; cansignhttpexchanges=yes\"\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-13'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/inception/security/inception-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Artificial Intelligence
- LLM
- Diffusion Models
- Code Completion
- Machine Learning
- Developer Tools
- Foundation Models
---
