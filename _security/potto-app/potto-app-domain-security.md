---
api_specs:
- filename: potto-app-journeys-api-openapi.yml
  format: yaml
  label: Potto Journeys API
  slug: potto-app-journeys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/potto-app/openapi/potto-app-journeys-api-openapi.yml
- filename: potto-app-learnables-api-openapi.yml
  format: yaml
  label: Potto Learnables API
  slug: potto-app-learnables-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/potto-app/openapi/potto-app-learnables-api-openapi.yml
- filename: potto-app-learning-api-openapi.yml
  format: yaml
  label: Potto Learning API
  slug: potto-app-learning-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/potto-app/openapi/potto-app-learning-api-openapi.yml
- filename: potto-app-lessons-api-openapi.yml
  format: yaml
  label: Potto Lessons API
  slug: potto-app-lessons-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/potto-app/openapi/potto-app-lessons-api-openapi.yml
- filename: potto-app-potto-japan-agent-api-api-openapi.yml
  format: yaml
  label: Potto Potto Japan Agent API
  slug: potto-app-potto-japan-agent-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/potto-app/openapi/potto-app-potto-japan-agent-api-api-openapi.yml
- filename: potto-app-worlds-api-openapi.yml
  format: yaml
  label: Potto Worlds API
  slug: potto-app-worlds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/potto-app/openapi/potto-app-worlds-api-openapi.yml
description: ''
domains:
- caa:
  - ;; connection timed out; no servers could be reached
  dmarc: false
  dns_aid:
    checked: '2026-11-21'
    published: false
  dnssec: true
  domain: potto.app
  spf: true
hosts:
- cert_expires: Jan  4 12:31:43 2027 GMT
  host: potto.app
  hsts: true
  hsts_max_age: 31556926
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Potto Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Potto, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC absent.'
provider_name: Potto
provider_slug: potto-app
slug: potto-app-domain-security
source_filename: potto-app-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-21'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: potto.app\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan  4 12:31:43 2027 GMT\n  hsts: true\n  hsts_max_age: 31556926\ndomains:\n- domain: potto.app\n  dnssec: true\n  caa:\n  - ;; connection timed out; no servers could be reached\n  spf: true\n  dmarc: false\n  dns_aid:\n    checked: '2026-11-21'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/potto-app/security/potto-app-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC
tags:
- Language Learning
- Japanese
- Education
- Mobile App
- Culture
---
