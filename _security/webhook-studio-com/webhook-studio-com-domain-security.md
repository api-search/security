---
api_specs:
- filename: webhook-studio-com-allowlist-api-openapi.yml
  format: yaml
  label: Webhook Studio Allowlist API
  slug: webhook-studio-com-allowlist-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/webhook-studio-com/openapi/webhook-studio-com-allowlist-api-openapi.yml
- filename: webhook-studio-com-destinations-api-openapi.yml
  format: yaml
  label: Webhook Studio Destinations API
  slug: webhook-studio-com-destinations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/webhook-studio-com/openapi/webhook-studio-com-destinations-api-openapi.yml
- filename: webhook-studio-com-endpoints-api-openapi.yml
  format: yaml
  label: Webhook Studio Endpoints API
  slug: webhook-studio-com-endpoints-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/webhook-studio-com/openapi/webhook-studio-com-endpoints-api-openapi.yml
- filename: webhook-studio-com-events-api-openapi.yml
  format: yaml
  label: Webhook Studio Events API
  slug: webhook-studio-com-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/webhook-studio-com/openapi/webhook-studio-com-events-api-openapi.yml
- filename: webhook-studio-com-labels-api-openapi.yml
  format: yaml
  label: Webhook Studio Labels API
  slug: webhook-studio-com-labels-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/webhook-studio-com/openapi/webhook-studio-com-labels-api-openapi.yml
- filename: webhook-studio-com-rules-api-openapi.yml
  format: yaml
  label: Webhook Studio Rules API
  slug: webhook-studio-com-rules-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/webhook-studio-com/openapi/webhook-studio-com-rules-api-openapi.yml
- filename: webhook-studio-com-schemas-api-openapi.yml
  format: yaml
  label: Webhook Studio Schemas API
  slug: webhook-studio-com-schemas-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/webhook-studio-com/openapi/webhook-studio-com-schemas-api-openapi.yml
- filename: webhook-studio-com-start-api-openapi.yml
  format: yaml
  label: Webhook Studio Start API
  slug: webhook-studio-com-start-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/webhook-studio-com/openapi/webhook-studio-com-start-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: webhook-studio.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 11 11:48:11 2027 GMT
  host: webhook-studio.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Webhook Studio Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Webhook Studio, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Webhook Studio
provider_slug: webhook-studio-com
slug: webhook-studio-com-domain-security
source_filename: webhook-studio-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: webhook-studio.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 11 11:48:11 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: webhook-studio.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/webhook-studio-com/security/webhook-studio-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Webhook
- Schema
- Integration
- Event Replay
---
