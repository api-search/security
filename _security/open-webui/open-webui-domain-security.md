---
api_specs:
- filename: open-webui-anthropic-api-openapi.yml
  format: yaml
  label: Open WebUI Anthropic API
  slug: open-webui-anthropic-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/open-webui/openapi/open-webui-anthropic-api-openapi.yml
- filename: open-webui-ollama-api-openapi.yml
  format: yaml
  label: Open WebUI Ollama API
  slug: open-webui-ollama-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/open-webui/openapi/open-webui-ollama-api-openapi.yml
- filename: open-webui-chat-completions-api-openapi.yml
  format: yaml
  label: Open WebUI Chat Completions API
  slug: open-webui-chat-completions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/open-webui/openapi/open-webui-chat-completions-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-10'
    published: false
  dnssec: false
  domain: openwebui.com
  spf: true
hosts:
- cert_expires: Feb 24 05:17:56 2027 GMT
  host: openwebui.com
  hsts: false
  https: true
  tls_version: TLSv1.3
- cert_expires: Feb  6 09:22:20 2027 GMT
  host: docs.openwebui.com
  hsts: true
  hsts_max_age: 31556952
  https: true
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Open WebUI Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Open WebUI, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Open WebUI
provider_slug: open-webui
slug: open-webui-domain-security
source_filename: open-webui-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-10'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: openwebui.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 24 05:17:56 2027 GMT\n  hsts: false\n- host: docs.openwebui.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  6 09:22:20 2027 GMT\n  hsts: true\n  hsts_max_age: 31556952\ndomains:\n- domain: openwebui.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-10'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/open-webui/security/open-webui-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- LLM
- Open Source
- Self-Hosted
- Ollama
- Chat UI
- RAG
---
