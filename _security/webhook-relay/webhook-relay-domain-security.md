---
api_specs:
- filename: webhook-relay-buckets-api-openapi.yml
  format: yaml
  label: Webhook Relay Buckets API
  slug: webhook-relay-buckets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/webhook-relay/openapi/webhook-relay-buckets-api-openapi.yml
- filename: webhook-relay-domains-api-openapi.yml
  format: yaml
  label: Webhook Relay Domains API
  slug: webhook-relay-domains-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/webhook-relay/openapi/webhook-relay-domains-api-openapi.yml
- filename: webhook-relay-functions-api-openapi.yml
  format: yaml
  label: Webhook Relay Functions API
  slug: webhook-relay-functions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/webhook-relay/openapi/webhook-relay-functions-api-openapi.yml
- filename: webhook-relay-inputs-api-openapi.yml
  format: yaml
  label: Webhook Relay Inputs API
  slug: webhook-relay-inputs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/webhook-relay/openapi/webhook-relay-inputs-api-openapi.yml
- filename: webhook-relay-logs-api-openapi.yml
  format: yaml
  label: Webhook Relay Logs API
  slug: webhook-relay-logs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/webhook-relay/openapi/webhook-relay-logs-api-openapi.yml
- filename: webhook-relay-outputs-api-openapi.yml
  format: yaml
  label: Webhook Relay Outputs API
  slug: webhook-relay-outputs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/webhook-relay/openapi/webhook-relay-outputs-api-openapi.yml
- filename: webhook-relay-tokens-api-openapi.yml
  format: yaml
  label: Webhook Relay Tokens API
  slug: webhook-relay-tokens-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/webhook-relay/openapi/webhook-relay-tokens-api-openapi.yml
- filename: webhook-relay-tunnels-api-openapi.yml
  format: yaml
  label: Webhook Relay Tunnels API
  slug: webhook-relay-tunnels-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/webhook-relay/openapi/webhook-relay-tunnels-api-openapi.yml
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
  domain: webhookrelay.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - ahrefs
  - google
hosts:
- cert_expires: Feb  4 09:39:53 2027 GMT
  host: webhookrelay.com
  hsts: false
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
- cert_expires: Jan 28 01:20:25 2027 GMT
  host: my.webhookrelay.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Webhook Relay Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Webhook Relay, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Webhook Relay
provider_slug: webhook-relay
slug: webhook-relay-domain-security
source_filename: webhook-relay-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: webhookrelay.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  4 09:39:53 2027 GMT\n  hsts: false\n- host: my.webhookrelay.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 28 01:20:25 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: webhookrelay.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - ahrefs\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/webhook-relay/security/webhook-relay-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Webhook
- API Gateway
- Integration
- Developer Tools
---
