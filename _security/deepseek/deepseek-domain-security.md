---
api_specs:
- filename: deepseek-completions-api-openapi.yml
  format: yaml
  label: DeepSeek Completions API
  slug: deepseek-completions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/deepseek/openapi/deepseek-completions-api-openapi.yml
- filename: deepseek-models-api-openapi.yml
  format: yaml
  label: DeepSeek Models API
  slug: deepseek-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/deepseek/openapi/deepseek-models-api-openapi.yml
- filename: deepseek-user-api-openapi.yml
  format: yaml
  label: DeepSeek User API
  slug: deepseek-user-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/deepseek/openapi/deepseek-user-api-openapi.yml
- filename: deepseek-chat-completions-api-openapi.yml
  format: yaml
  label: DeepSeek Chat Completions API
  slug: deepseek-chat-completions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/deepseek/openapi/deepseek-chat-completions-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - d3bbv8sr76az5s.cloudfront.net.
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: deepseek.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: May 28 06:37:14 2027 GMT
  host: www.deepseek.com
  hsts: false
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb 25 23:59:59 2027 GMT
  host: api-docs.deepseek.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: May 28 06:37:14 2027 GMT
  host: api.deepseek.com
  hsts: null
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: DeepSeek Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for DeepSeek, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: DeepSeek
provider_slug: deepseek
slug: deepseek-domain-security
source_filename: deepseek-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.deepseek.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 28 06:37:14 2027 GMT\n  hsts: false\n- host: api-docs.deepseek.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 25 23:59:59 2027 GMT\n  hsts: false\n- host: api.deepseek.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 28 06:37:14 2027 GMT\n  hsts: null\ndomains:\n- domain: deepseek.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - d3bbv8sr76az5s.cloudfront.net.\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n\
  \  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/deepseek/security/deepseek-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Artificial Intelligence
- Chat
- Chat Completions
- LLM
- Reasoning
- Code Completion
- Foundation Models
---
