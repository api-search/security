---
api_specs:
- filename: llm-broker-net-account-api-openapi.yml
  format: yaml
  label: LLM Broker Account API
  slug: llm-broker-net-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/llm-broker-net/openapi/llm-broker-net-account-api-openapi.yml
- filename: llm-broker-net-account-payment-api-openapi.yml
  format: yaml
  label: LLM Broker Account & payment API
  slug: llm-broker-net-account-payment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/llm-broker-net/openapi/llm-broker-net-account-payment-api-openapi.yml
- filename: llm-broker-net-chat-api-openapi.yml
  format: yaml
  label: LLM Broker Chat API
  slug: llm-broker-net-chat-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/llm-broker-net/openapi/llm-broker-net-chat-api-openapi.yml
- filename: llm-broker-net-models-api-openapi.yml
  format: yaml
  label: LLM Broker Models API
  slug: llm-broker-net-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/llm-broker-net/openapi/llm-broker-net-models-api-openapi.yml
- filename: llm-broker-net-openai-compatible-api-openapi.yml
  format: yaml
  label: LLM Broker Open AI Compatible API
  slug: llm-broker-net-openai-compatible-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/llm-broker-net/openapi/llm-broker-net-openai-compatible-api-openapi.yml
- filename: llm-broker-net-routing-api-openapi.yml
  format: yaml
  label: LLM Broker Routing API
  slug: llm-broker-net-routing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/llm-broker-net/openapi/llm-broker-net-routing-api-openapi.yml
- filename: llm-broker-net-status-api-openapi.yml
  format: yaml
  label: LLM Broker Status API
  slug: llm-broker-net-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/llm-broker-net/openapi/llm-broker-net-status-api-openapi.yml
- filename: llm-broker-net-video-api-openapi.yml
  format: yaml
  label: LLM Broker Video API
  slug: llm-broker-net-video-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/llm-broker-net/openapi/llm-broker-net-video-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: llm-broker.net
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 20 15:03:42 2027 GMT
  host: llm-broker.net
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
- cert_expires: Feb 18 12:19:44 2027 GMT
  host: api.llm-broker.net
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: LLM Broker Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for LLM Broker, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: LLM Broker
provider_slug: llm-broker-net
slug: llm-broker-net-domain-security
source_filename: llm-broker-net-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: llm-broker.net\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 20 15:03:42 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.llm-broker.net\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 18 12:19:44 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: llm-broker.net\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/llm-broker-net/security/llm-broker-net-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Company
---
