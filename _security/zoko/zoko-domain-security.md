---
api_specs:
- filename: zoko-account-api-openapi.yml
  format: yaml
  label: Zoko Account API
  slug: zoko-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zoko/openapi/zoko-account-api-openapi.yml
- filename: zoko-agent-management-api-openapi.yml
  format: yaml
  label: Zoko Agent Management API
  slug: zoko-agent-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zoko/openapi/zoko-agent-management-api-openapi.yml
- filename: zoko-customer-api-openapi.yml
  format: yaml
  label: Zoko Customer API
  slug: zoko-customer-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zoko/openapi/zoko-customer-api-openapi.yml
- filename: zoko-customer-attributes-api-openapi.yml
  format: yaml
  label: Zoko Customer Attributes API
  slug: zoko-customer-attributes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zoko/openapi/zoko-customer-attributes-api-openapi.yml
- filename: zoko-group-api-openapi.yml
  format: yaml
  label: Zoko Group API
  slug: zoko-group-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zoko/openapi/zoko-group-api-openapi.yml
- filename: zoko-message-api-openapi.yml
  format: yaml
  label: Zoko Message API
  slug: zoko-message-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zoko/openapi/zoko-message-api-openapi.yml
- filename: zoko-segment-api-openapi.yml
  format: yaml
  label: Zoko Segment API
  slug: zoko-segment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zoko/openapi/zoko-segment-api-openapi.yml
- filename: zoko-webhook-api-openapi.yml
  format: yaml
  label: Zoko Webhook API
  slug: zoko-webhook-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zoko/openapi/zoko-webhook-api-openapi.yml
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-24'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: zoko.io
  mta_sts: false
  mx: 6
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Jan 26 05:00:19 2027 GMT
  host: www.zoko.io
  hsts: true
  hsts_max_age: 31536000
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
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Zoko Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Zoko, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Zoko
provider_slug: zoko
slug: zoko-domain-security
source_filename: zoko-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.zoko.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 26 05:00:19 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: zoko.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 6\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/zoko/security/zoko-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- WhatsApp
- Messaging
- Shopify Integration
- E-commerce Automation
- Customer Service
- WhatsApp Marketing
- AI Chatbots
---
