---
api_specs:
- filename: izap-ai-api-tokens-api-openapi.yml
  format: yaml
  label: iZap.ai API Tokens API
  slug: izap-ai-api-tokens-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/izap-ai/openapi/izap-ai-api-tokens-api-openapi.yml
- filename: izap-ai-business-library-api-openapi.yml
  format: yaml
  label: iZap.ai Business Library API
  slug: izap-ai-business-library-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/izap-ai/openapi/izap-ai-business-library-api-openapi.yml
- filename: izap-ai-businesses-api-openapi.yml
  format: yaml
  label: iZap.ai Businesses API
  slug: izap-ai-businesses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/izap-ai/openapi/izap-ai-businesses-api-openapi.yml
- filename: izap-ai-chats-api-openapi.yml
  format: yaml
  label: iZap.ai Chats API
  slug: izap-ai-chats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/izap-ai/openapi/izap-ai-chats-api-openapi.yml
- filename: izap-ai-contacts-api-openapi.yml
  format: yaml
  label: iZap.ai Contacts API
  slug: izap-ai-contacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/izap-ai/openapi/izap-ai-contacts-api-openapi.yml
- filename: izap-ai-menus-api-openapi.yml
  format: yaml
  label: iZap.ai Menus API
  slug: izap-ai-menus-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/izap-ai/openapi/izap-ai-menus-api-openapi.yml
- filename: izap-ai-messages-api-openapi.yml
  format: yaml
  label: iZap.ai Messages API
  slug: izap-ai-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/izap-ai/openapi/izap-ai-messages-api-openapi.yml
- filename: izap-ai-transmissions-api-openapi.yml
  format: yaml
  label: iZap.ai Transmissions API
  slug: izap-ai-transmissions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/izap-ai/openapi/izap-ai-transmissions-api-openapi.yml
- filename: izap-ai-webhooks-api-openapi.yml
  format: yaml
  label: iZap.ai Webhooks API
  slug: izap-ai-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/izap-ai/openapi/izap-ai-webhooks-api-openapi.yml
- filename: izap-ai-whatsapp-cloud-api-openapi.yml
  format: yaml
  label: iZap.ai Whatsapp Cloud API
  slug: izap-ai-whatsapp-cloud-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/izap-ai/openapi/izap-ai-whatsapp-cloud-api-openapi.yml
- filename: izap-ai-whatsapp-templates-api-openapi.yml
  format: yaml
  label: iZap.ai Whatsapp Templates API
  slug: izap-ai-whatsapp-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/izap-ai/openapi/izap-ai-whatsapp-templates-api-openapi.yml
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
  domain: izap.ai
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - facebook
  - google
hosts:
- cert_expires: Feb  9 22:58:00 2027 GMT
  host: izap.ai
  hsts: true
  hsts_max_age: 31536000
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
- cert_expires: Feb  1 04:14:24 2027 GMT
  host: devs.izap.ai
  hsts: true
  hsts_max_age: 63072000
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
- cert_expires: Feb 13 18:21:26 2027 GMT
  host: api.izap.ai
  hsts: null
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
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: iZap.ai Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for iZap.ai, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: iZap.ai
provider_slug: izap-ai
slug: izap-ai-domain-security
source_filename: izap-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: izap.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  9 22:58:00 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: devs.izap.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  1 04:14:24 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.izap.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 13 18:21:26 2027 GMT\n  hsts: null\ndomains:\n- domain: izap.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n \
  \ - facebook\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/izap-ai/security/izap-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- WhatsApp
- Restaurant
---
