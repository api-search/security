---
api_specs:
- filename: vercel-webhooks-asyncapi.yml
  format: yaml
  label: Vercel Webhooks
  slug: vercel-webhooks
  spec_type: AsyncAPI
  url: https://raw.githubusercontent.com/api-evangelist/vercel/refs/heads/main/asyncapi/vercel-webhooks-asyncapi.yml
- filename: vercel-chats-api-openapi.yml
  format: yaml
  label: Vercel Chats API
  slug: vercel-chats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vercel/openapi/vercel-chats-api-openapi.yml
- filename: vercel-embeddings-api-openapi.yml
  format: yaml
  label: Vercel Embeddings API
  slug: vercel-embeddings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vercel/openapi/vercel-embeddings-api-openapi.yml
- filename: vercel-models-api-openapi.yml
  format: yaml
  label: Vercel Models API
  slug: vercel-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vercel/openapi/vercel-models-api-openapi.yml
- filename: vercel-perimeters-api-openapi.yml
  format: yaml
  label: Vercel Perimeters API
  slug: vercel-perimeters-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vercel/openapi/vercel-perimeters-api-openapi.yml
- filename: vercel-chat-completions-api-openapi.yml
  format: yaml
  label: Vercel Chat Completions API
  slug: vercel-chat-completions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vercel/openapi/vercel-chat-completions-api-openapi.yml
description: ''
domains:
- bimi: true
  caa:
  - 0 issue "sectigo.com"
  - 0 issue "pki.goog"
  - 0 issue "letsencrypt.org"
  - 0 issue "globalsign.com"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: vercel.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - ahrefs
  - anthropic
  - apple
  - docusign
  - google
  - microsoft
  - openai
  - stripe
hosts:
- cert_expires: Feb 25 03:47:19 2027 GMT
  host: www.vercel.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 25 03:47:19 2027 GMT
  host: vercel.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 25 03:47:19 2027 GMT
  host: api.vercel.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Vercel Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Vercel, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Vercel
provider_slug: vercel
slug: vercel-domain-security
source_filename: vercel-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.vercel.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 25 03:47:19 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: vercel.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 25 03:47:19 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.vercel.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 25 03:47:19 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: vercel.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"sectigo.com\"\n  - 0 issue \"pki.goog\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"globalsign.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - ahrefs\n  - anthropic\n  - apple\n  - docusign\n  - google\n  - microsoft\n\
  \  - openai\n  - stripe\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/vercel/security/vercel-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- AI Gateway
- Gateways
- Observability
- Webhook
- Serverless
- Hosting
- Deployment
---
