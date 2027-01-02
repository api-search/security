---
api_specs:
- filename: feyn-cutout-api-openapi.yml
  format: yaml
  label: Feyn Cutout API
  slug: feyn-cutout-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/feyn/openapi/feyn-cutout-api-openapi.yml
- filename: feyn-extract-api-openapi.yml
  format: yaml
  label: Feyn Extract API
  slug: feyn-extract-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/feyn/openapi/feyn-extract-api-openapi.yml
- filename: feyn-health-api-openapi.yml
  format: yaml
  label: Feyn Health API
  slug: feyn-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/feyn/openapi/feyn-health-api-openapi.yml
- filename: feyn-judgments-api-openapi.yml
  format: yaml
  label: Feyn Judgments API
  slug: feyn-judgments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/feyn/openapi/feyn-judgments-api-openapi.yml
- filename: feyn-models-api-openapi.yml
  format: yaml
  label: Feyn Models API
  slug: feyn-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/feyn/openapi/feyn-models-api-openapi.yml
- filename: feyn-observability-api-openapi.yml
  format: yaml
  label: Feyn Observability API
  slug: feyn-observability-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/feyn/openapi/feyn-observability-api-openapi.yml
- filename: feyn-projects-api-openapi.yml
  format: yaml
  label: Feyn Projects API
  slug: feyn-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/feyn/openapi/feyn-projects-api-openapi.yml
- filename: feyn-scores-api-openapi.yml
  format: yaml
  label: Feyn Scores API
  slug: feyn-scores-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/feyn/openapi/feyn-scores-api-openapi.yml
- filename: feyn-systemone-api-openapi.yml
  format: yaml
  label: Feyn Systemone API
  slug: feyn-systemone-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/feyn/openapi/feyn-systemone-api-openapi.yml
- filename: feyn-traces-api-openapi.yml
  format: yaml
  label: Feyn Traces API
  slug: feyn-traces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/feyn/openapi/feyn-traces-api-openapi.yml
- filename: feyn-tune-api-openapi.yml
  format: yaml
  label: Feyn Tune API
  slug: feyn-tune-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/feyn/openapi/feyn-tune-api-openapi.yml
- filename: feyn-chat-completions-api-openapi.yml
  format: yaml
  label: Feyn Chat Completions API
  slug: feyn-chat-completions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/feyn/openapi/feyn-chat-completions-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-16'
    published: false
  dnssec: false
  domain: usefeyn.com
  spf: true
hosts:
- cert_expires: Feb 26 06:18:22 2027 GMT
  host: www.usefeyn.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Feyn Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Feyn, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Feyn
provider_slug: feyn
slug: feyn-domain-security
source_filename: feyn-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-16'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.usefeyn.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 26 06:18:22 2027 GMT\n  hsts: false\ndomains:\n- domain: usefeyn.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-16'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/feyn/security/feyn-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Artificial Intelligence
- Machine Learning
- Inference
- Developer Platform
---
