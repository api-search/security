---
api_specs:
- filename: sentfrom-ai-account-api-openapi.yml
  format: yaml
  label: Brightboard AI Ltd Account API
  slug: sentfrom-ai-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sentfrom-ai/openapi/sentfrom-ai-account-api-openapi.yml
- filename: sentfrom-ai-attachments-api-openapi.yml
  format: yaml
  label: Brightboard AI Ltd Attachments API
  slug: sentfrom-ai-attachments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sentfrom-ai/openapi/sentfrom-ai-attachments-api-openapi.yml
- filename: sentfrom-ai-domains-api-openapi.yml
  format: yaml
  label: Brightboard AI Ltd Domains API
  slug: sentfrom-ai-domains-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sentfrom-ai/openapi/sentfrom-ai-domains-api-openapi.yml
- filename: sentfrom-ai-drafts-api-openapi.yml
  format: yaml
  label: Brightboard AI Ltd Drafts API
  slug: sentfrom-ai-drafts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sentfrom-ai/openapi/sentfrom-ai-drafts-api-openapi.yml
- filename: sentfrom-ai-inboxes-api-openapi.yml
  format: yaml
  label: Brightboard AI Ltd Inboxes API
  slug: sentfrom-ai-inboxes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sentfrom-ai/openapi/sentfrom-ai-inboxes-api-openapi.yml
- filename: sentfrom-ai-labels-api-openapi.yml
  format: yaml
  label: Brightboard AI Ltd Labels API
  slug: sentfrom-ai-labels-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sentfrom-ai/openapi/sentfrom-ai-labels-api-openapi.yml
- filename: sentfrom-ai-lists-api-openapi.yml
  format: yaml
  label: Brightboard AI Ltd Lists API
  slug: sentfrom-ai-lists-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sentfrom-ai/openapi/sentfrom-ai-lists-api-openapi.yml
- filename: sentfrom-ai-messages-api-openapi.yml
  format: yaml
  label: Brightboard AI Ltd Messages API
  slug: sentfrom-ai-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sentfrom-ai/openapi/sentfrom-ai-messages-api-openapi.yml
- filename: sentfrom-ai-threads-api-openapi.yml
  format: yaml
  label: Brightboard AI Ltd Threads API
  slug: sentfrom-ai-threads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sentfrom-ai/openapi/sentfrom-ai-threads-api-openapi.yml
- filename: sentfrom-ai-webhooks-api-openapi.yml
  format: yaml
  label: Brightboard AI Ltd Webhooks API
  slug: sentfrom-ai-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sentfrom-ai/openapi/sentfrom-ai-webhooks-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: sentfrom.ai
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  6 20:49:27 2027 GMT
  host: sentfrom.ai
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  6 20:43:03 2027 GMT
  host: docs.sentfrom.ai
  hsts: true
  hsts_max_age: 63072000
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
- cert_expires: Mar 10 05:29:47 2027 GMT
  host: api.sentfrom.ai
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Brightboard AI Ltd Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Brightboard AI Ltd, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Brightboard AI Ltd
provider_slug: sentfrom-ai
slug: sentfrom-ai-domain-security
source_filename: sentfrom-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: sentfrom.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  6 20:49:27 2027 GMT\n  hsts: false\n- host: docs.sentfrom.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  6 20:43:03 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.sentfrom.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 10 05:29:47 2027 GMT\n  hsts: null\ndomains:\n- domain: sentfrom.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n\
  \    published: false\n"
source_yaml_url: https://artifacts.apis.io/sentfrom-ai/security/sentfrom-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Email
- Artificial Intelligence
- Infrastructure
- Messaging
---
