---
api_specs:
- filename: granola-inbox-messages-api-openapi.yml
  format: yaml
  label: Granola Inbox Messages API
  slug: granola-inbox-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/granola/openapi/granola-inbox-messages-api-openapi.yml
- filename: granola-inboxes-api-openapi.yml
  format: yaml
  label: Granola Inboxes API
  slug: granola-inboxes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/granola/openapi/granola-inboxes-api-openapi.yml
- filename: granola-analytics-api-openapi.yml
  format: yaml
  label: Granola Analytics API
  slug: granola-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/granola/openapi/granola-analytics-api-openapi.yml
- filename: granola-audit-api-openapi.yml
  format: yaml
  label: Granola Audit API
  slug: granola-audit-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/granola/openapi/granola-audit-api-openapi.yml
- filename: granola-folders-api-openapi.yml
  format: yaml
  label: Granola Folders API
  slug: granola-folders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/granola/openapi/granola-folders-api-openapi.yml
- filename: granola-legal-holds-api-openapi.yml
  format: yaml
  label: Granola Legal Holds API
  slug: granola-legal-holds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/granola/openapi/granola-legal-holds-api-openapi.yml
- filename: granola-notes-api-openapi.yml
  format: yaml
  label: Granola Notes API
  slug: granola-notes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/granola/openapi/granola-notes-api-openapi.yml
- filename: granola-spaces-api-openapi.yml
  format: yaml
  label: Granola Spaces API
  slug: granola-spaces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/granola/openapi/granola-spaces-api-openapi.yml
- filename: granola-transcript-imports-api-openapi.yml
  format: yaml
  label: Granola Transcript Imports API
  slug: granola-transcript-imports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/granola/openapi/granola-transcript-imports-api-openapi.yml
- filename: granola-webhook-endpoints-api-openapi.yml
  format: yaml
  label: Granola Webhook Endpoints API
  slug: granola-webhook-endpoints-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/granola/openapi/granola-webhook-endpoints-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  - 0 issue "amazon.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: granola.ai
  mta_sts: true
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: true
  txt_verifications:
  - google
  - hubspot
  - microsoft
- bimi: true
  caa:
  - 0 issue "pki.goog"
  - 0 issue "amazon.com"
  - 0 issue "certainly.com"
  - 0 issue "digicert.com"
  - 0 issue "globalsign.com"
  - 0 issue "letsencrypt.org"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: zapier.com
  mta_sts: true
  mx: 7
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: true
  txt_verifications:
  - anthropic
  - apple
  - atlassian
  - docusign
  - facebook
  - google
  - microsoft
  - openai
  - stripe
hosts:
- cert_expires: Jan 19 20:46:49 2027 GMT
  host: www.granola.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 25 23:59:59 2027 GMT
  host: zapier.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: May 10 23:59:59 2027 GMT
  host: public-api.granola.ai
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Granola Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Granola, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Granola
provider_slug: granola
slug: granola-domain-security
source_filename: granola-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.granola.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 19 20:46:49 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: zapier.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 25 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: public-api.granola.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 10 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: granola.ai\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  - 0 issue \"amazon.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - hubspot\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n\
  \  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: zapier.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"pki.goog\"\n  - 0 issue \"amazon.com\"\n  - 0 issue \"certainly.com\"\n  - 0 issue \"digicert.com\"\n  - 0 issue \"globalsign.com\"\n  - 0 issue \"letsencrypt.org\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - docusign\n  - facebook\n  - google\n  - microsoft\n  - openai\n  - stripe\n  mx: 7\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/granola/security/granola-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Artificial Intelligence
- Meeting Notes
- Transcription
- Productivity
- MCP
- Zapier
- Business
- Enterprise
---
