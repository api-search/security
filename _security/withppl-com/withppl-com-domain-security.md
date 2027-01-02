---
api_specs:
- filename: withppl-com-account-api-openapi.yml
  format: yaml
  label: ppl Account API
  slug: withppl-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/withppl-com/openapi/withppl-com-account-api-openapi.yml
- filename: withppl-com-agent-api-openapi.yml
  format: yaml
  label: ppl Agent API
  slug: withppl-com-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/withppl-com/openapi/withppl-com-agent-api-openapi.yml
- filename: withppl-com-connect-api-openapi.yml
  format: yaml
  label: ppl Connect API
  slug: withppl-com-connect-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/withppl-com/openapi/withppl-com-connect-api-openapi.yml
- filename: withppl-com-contacts-api-openapi.yml
  format: yaml
  label: ppl Contacts API
  slug: withppl-com-contacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/withppl-com/openapi/withppl-com-contacts-api-openapi.yml
- filename: withppl-com-interactions-api-openapi.yml
  format: yaml
  label: ppl Interactions API
  slug: withppl-com-interactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/withppl-com/openapi/withppl-com-interactions-api-openapi.yml
- filename: withppl-com-journal-api-openapi.yml
  format: yaml
  label: ppl Journal API
  slug: withppl-com-journal-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/withppl-com/openapi/withppl-com-journal-api-openapi.yml
- filename: withppl-com-notes-api-openapi.yml
  format: yaml
  label: ppl Notes API
  slug: withppl-com-notes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/withppl-com/openapi/withppl-com-notes-api-openapi.yml
- filename: withppl-com-reminders-api-openapi.yml
  format: yaml
  label: ppl Reminders API
  slug: withppl-com-reminders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/withppl-com/openapi/withppl-com-reminders-api-openapi.yml
- filename: withppl-com-search-api-openapi.yml
  format: yaml
  label: ppl Search API
  slug: withppl-com-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/withppl-com/openapi/withppl-com-search-api-openapi.yml
- filename: withppl-com-tasks-api-openapi.yml
  format: yaml
  label: ppl Tasks API
  slug: withppl-com-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/withppl-com/openapi/withppl-com-tasks-api-openapi.yml
- filename: withppl-com-webhooks-api-openapi.yml
  format: yaml
  label: ppl Webhooks API
  slug: withppl-com-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/withppl-com/openapi/withppl-com-webhooks-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "pki.goog"
  - 0 issue "sectigo.com"
  - 0 issue "letsencrypt.org"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: withppl.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  4 16:08:19 2027 GMT
  host: withppl.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: ppl Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for ppl, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: ppl
provider_slug: withppl-com
slug: withppl-com-domain-security
source_filename: withppl-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: withppl.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  4 16:08:19 2027 GMT\n  hsts: false\ndomains:\n- domain: withppl.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"pki.goog\"\n  - 0 issue \"sectigo.com\"\n  - 0 issue \"letsencrypt.org\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/withppl-com/security/withppl-com-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Personal CRM
- AI Integration
- Contacts Management
- Privacy Focus
- Beta
---
