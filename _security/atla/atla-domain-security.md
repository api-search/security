---
api_specs:
- filename: atla-sdk-api-openapi.yml
  format: yaml
  label: Atla SDK API
  slug: atla-sdk-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/atla/openapi/atla-sdk-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-07'
    published: false
  dnssec: true
  domain: atla-ai.com
  spf: true
hosts:
- host: www.atla-ai.com
  https: false
- cert_expires: Feb 13 09:06:35 2027 GMT
  host: docs.atla-ai.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
- host: app.atla-ai.com
  hsts: null
  https: true
  tls_cert_error: '[SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed: certificate has expired (_ssl.c:1082)'
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Atla Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Atla, probed live across 3 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: Atla
provider_slug: atla
slug: atla-domain-security
source_filename: atla-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-07'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.atla-ai.com\n  https: false\n- host: docs.atla-ai.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 13 09:06:35 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: app.atla-ai.com\n  https: true\n  tls_cert_error: '[SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed: certificate has\n    expired (_ssl.c:1082)'\n  hsts: null\ndomains:\n- domain: atla-ai.com\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-07'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/atla/security/atla-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Software-as-a-Service
- Artificial Intelligence
- LLM Evaluation
- AI Agents
- Observability
- Monitoring
- OpenTelemetry
---
