---
api_specs:
- filename: avoca-analytics-v1-api-openapi.yml
  format: yaml
  label: Avoca Analytics (v1) API
  slug: avoca-analytics-v1-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/avoca/openapi/avoca-analytics-v1-api-openapi.yml
- filename: avoca-calls-api-openapi.yml
  format: yaml
  label: Avoca Calls API
  slug: avoca-calls-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/avoca/openapi/avoca-calls-api-openapi.yml
- filename: avoca-coach-api-openapi.yml
  format: yaml
  label: Avoca Coach API
  slug: avoca-coach-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/avoca/openapi/avoca-coach-api-openapi.yml
- filename: avoca-leads-api-openapi.yml
  format: yaml
  label: Avoca Leads API
  slug: avoca-leads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/avoca/openapi/avoca-leads-api-openapi.yml
- filename: avoca-outbound-texting-api-openapi.yml
  format: yaml
  label: Avoca Outbound Texting API
  slug: avoca-outbound-texting-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/avoca/openapi/avoca-outbound-texting-api-openapi.yml
- filename: avoca-scheduler-analytics-v0-api-openapi.yml
  format: yaml
  label: Avoca Scheduler Analytics (v0) API
  slug: avoca-scheduler-analytics-v0-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/avoca/openapi/avoca-scheduler-analytics-v0-api-openapi.yml
- filename: avoca-sessions-bookings-api-openapi.yml
  format: yaml
  label: Avoca Sessions & Bookings API
  slug: avoca-sessions-bookings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/avoca/openapi/avoca-sessions-bookings-api-openapi.yml
- filename: avoca-teams-api-openapi.yml
  format: yaml
  label: Avoca Teams API
  slug: avoca-teams-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/avoca/openapi/avoca-teams-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "amazon.com"
  - 0 issue "amazonaws.com"
  - 0 issue "amazontrust.com"
  - 0 issue "awstrust.com"
  - 0 issue "globalsign.com"
  - 0 issue "letsencrypt.org"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: avoca.ai
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - google
  - microsoft
  - notion
  - openai
  - slack
hosts:
- cert_expires: Mar 16 21:07:10 2027 GMT
  host: www.avoca.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- host: docs.avoca.ai
  https: false
  https_record:
    present: false
- cert_expires: Jan 17 15:06:43 2027 GMT
  host: enterprise-api.avoca.ai
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Avoca Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Avoca, probed live across 3 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Avoca
provider_slug: avoca
slug: avoca-domain-security
source_filename: avoca-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.avoca.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 16 21:07:10 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.avoca.ai\n  https_record:\n    present: false\n  https: false\n- host: enterprise-api.avoca.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 17 15:06:43 2027 GMT\n  hsts: null\ndomains:\n- domain: avoca.ai\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"amazon.com\"\n  - 0 issue \"amazonaws.com\"\n  - 0 issue \"amazontrust.com\"\n  - 0 issue \"awstrust.com\"\n  - 0 issue \"globalsign.com\"\n  - 0 issue \"letsencrypt.org\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - google\n  - microsoft\n  - notion\n  - openai\n  - slack\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n\
  \  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/avoca/security/avoca-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Artificial Intelligence
- Voice AI
- Conversational AI
- Customer Service
- Contact Center
- Home Services
- Field Service Management
- Scheduling
- Analytics
- Webhook
- Enterprise API
---
