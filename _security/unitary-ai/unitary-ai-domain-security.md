---
api_specs:
- filename: unitary-ai-api-authentication-api-openapi.yml
  format: yaml
  label: Unitary AI API Authentication API
  slug: unitary-ai-api-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unitary-ai/openapi/unitary-ai-api-authentication-api-openapi.yml
- filename: unitary-ai-detoxify-api-openapi.yml
  format: yaml
  label: Unitary AI Detoxify API
  slug: unitary-ai-detoxify-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unitary-ai/openapi/unitary-ai-detoxify-api-openapi.yml
- filename: unitary-ai-items-characteristics-api-openapi.yml
  format: yaml
  label: Unitary AI Items & Characteristics API
  slug: unitary-ai-items-characteristics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unitary-ai/openapi/unitary-ai-items-characteristics-api-openapi.yml
- filename: unitary-ai-moderation-api-openapi.yml
  format: yaml
  label: Unitary AI Moderation API
  slug: unitary-ai-moderation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unitary-ai/openapi/unitary-ai-moderation-api-openapi.yml
- filename: unitary-ai-policy-classification-api-openapi.yml
  format: yaml
  label: Unitary AI Policy Classification API
  slug: unitary-ai-policy-classification-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unitary-ai/openapi/unitary-ai-policy-classification-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issuewild "digicert.com; cansignhttpexchanges=yes"
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "pki.goog; cansignhttpexchanges=yes"
  - 0 issuewild "sectigo.com"
  - 0 issuewild "ssl.com"
  - 0 iodef "mailto:security@unitary.ai"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: unitary.ai
  mta_sts: true
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: true
  txt_verifications:
  - anthropic
  - google
  - microsoft
hosts:
- cert_expires: Mar  5 09:53:34 2027 GMT
  host: www.unitary.ai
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
- cert_expires: Jan 24 00:40:41 2027 GMT
  host: docs.unitary.ai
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
- cert_expires: Feb  1 22:58:01 2027 GMT
  host: api.unitary.ai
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
name: Unitary AI Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Unitary AI, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Unitary AI
provider_slug: unitary-ai
slug: unitary-ai-domain-security
source_filename: unitary-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.unitary.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  5 09:53:34 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.unitary.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 24 00:40:41 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.unitary.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  1 22:58:01 2027 GMT\n  hsts: null\ndomains:\n- domain: unitary.ai\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issuewild \"digicert.com; cansignhttpexchanges=yes\"\
  \n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issuewild \"sectigo.com\"\n  - 0 issuewild \"ssl.com\"\n  - 0 iodef \"mailto:security@unitary.ai\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - google\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/unitary-ai/security/unitary-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Software-as-a-Service
- Content Moderation
- Trust and Safety
- Artificial Intelligence
- Machine Learning
- Computer Vision
- Video
- Virtual Agents
---
