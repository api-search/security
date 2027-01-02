---
api_specs:
- filename: kontent-ai-assets-api-openapi.yml
  format: yaml
  label: Kontent AI Assets API
  slug: kontent-ai-assets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kontent-ai/openapi/kontent-ai-assets-api-openapi.yml
- filename: kontent-ai-items-api-openapi.yml
  format: yaml
  label: Kontent AI Items API
  slug: kontent-ai-items-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kontent-ai/openapi/kontent-ai-items-api-openapi.yml
- filename: kontent-ai-items-feed-api-openapi.yml
  format: yaml
  label: Kontent AI Items Feed API
  slug: kontent-ai-items-feed-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kontent-ai/openapi/kontent-ai-items-feed-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 iodef "mailto:security@kontent.ai"
  - 0 issue "digicert.com"
  - 0 issue "globalsign.com"
  - 0 issue "godaddy.com"
  - 0 issue "letsencrypt.org"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: kontent.ai
  mta_sts: true
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: true
  txt_verifications:
  - anthropic
  - apple
  - atlassian
  - facebook
  - google
  - microsoft
  - postman
hosts:
- cert_expires: Mar  3 11:54:01 2027 GMT
  host: kontent.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  3 11:54:01 2027 GMT
  host: deliver.kontent.ai
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  3 11:54:01 2027 GMT
  host: preview-deliver.kontent.ai
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Kontent AI Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Kontent AI, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Kontent AI
provider_slug: kontent-ai
slug: kontent-ai-domain-security
source_filename: kontent-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: kontent.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  3 11:54:01 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: deliver.kontent.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  3 11:54:01 2027 GMT\n  hsts: null\n- host: preview-deliver.kontent.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  3 11:54:01 2027 GMT\n  hsts: null\ndomains:\n- domain: kontent.ai\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 iodef \"mailto:security@kontent.ai\"\n  - 0 issue \"digicert.com\"\n  - 0 issue \"globalsign.com\"\n  - 0 issue \"godaddy.com\"\n  - 0 issue \"letsencrypt.org\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - facebook\n  - google\n \
  \ - microsoft\n  - postman\n  mx: 1\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/kontent-ai/security/kontent-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- CMS
- Content
- GraphQL
- Headless CMS
- Content Management
---
