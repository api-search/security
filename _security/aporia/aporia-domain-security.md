---
api_specs:
- filename: aporia-api-reference-openapi-generated.yml
  format: yaml
  label: Aporia api reference API
  slug: api-reference-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aporia/openapi/_ae-authored/aporia-api-reference-openapi-generated.yml
- filename: aporia-dataprime-openapi-generated.yml
  format: yaml
  label: Aporia dataprime API
  slug: dataprime-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aporia/openapi/_ae-authored/aporia-dataprime-openapi-generated.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-07'
    published: false
  dnssec: false
  domain: aporia.com
  spf: true
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-07'
    published: false
  dnssec: false
  domain: coralogix.com
  spf: true
hosts:
- host: www.aporia.com
  https: false
- cert_expires: Mar  5 18:10:35 2027 GMT
  host: coralogix.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
- cert_expires: Mar  5 18:10:35 2027 GMT
  host: api.eu2.coralogix.com
  hsts: null
  https: true
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Aporia Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Aporia, probed live across 3 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Aporia
provider_slug: aporia
slug: aporia-domain-security
source_filename: aporia-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-07'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.aporia.com\n  https: false\n- host: coralogix.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  5 18:10:35 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.eu2.coralogix.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  5 18:10:35 2027 GMT\n  hsts: null\ndomains:\n- domain: aporia.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-07'\n    published: false\n- domain: coralogix.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-07'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/aporia/security/aporia-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- AI Guardrails
- ML Observability
- LLM Monitoring
- Coralogix
- Acquired
- Hallucination Detection
- Policy Enforcement
---
