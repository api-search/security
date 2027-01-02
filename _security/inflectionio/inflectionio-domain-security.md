---
api_specs:
- filename: inflectionio-contact-activity-api-openapi.yml
  format: yaml
  label: Inflection.io Contact Activity API
  slug: inflectionio-contact-activity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/inflectionio/openapi/inflectionio-contact-activity-api-openapi.yml
- filename: inflectionio-contacts-api-openapi.yml
  format: yaml
  label: Inflection.io Contacts API
  slug: inflectionio-contacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/inflectionio/openapi/inflectionio-contacts-api-openapi.yml
- filename: inflectionio-emails-api-openapi.yml
  format: yaml
  label: Inflection.io Emails API
  slug: inflectionio-emails-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/inflectionio/openapi/inflectionio-emails-api-openapi.yml
- filename: inflectionio-email-versions-api-openapi.yml
  format: yaml
  label: Inflection.io Email Versions API
  slug: inflectionio-email-versions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/inflectionio/openapi/inflectionio-email-versions-api-openapi.yml
- filename: inflectionio-journeys-api-openapi.yml
  format: yaml
  label: Inflection.io Journeys API
  slug: inflectionio-journeys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/inflectionio/openapi/inflectionio-journeys-api-openapi.yml
- filename: inflectionio-lists-api-openapi.yml
  format: yaml
  label: Inflection.io Lists API
  slug: inflectionio-lists-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/inflectionio/openapi/inflectionio-lists-api-openapi.yml
- filename: inflectionio-organizations-api-openapi.yml
  format: yaml
  label: Inflection.io Organizations API
  slug: inflectionio-organizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/inflectionio/openapi/inflectionio-organizations-api-openapi.yml
- filename: inflectionio-product-users-api-openapi.yml
  format: yaml
  label: Inflection.io Product Users API
  slug: inflectionio-product-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/inflectionio/openapi/inflectionio-product-users-api-openapi.yml
- filename: inflectionio-stats-api-openapi.yml
  format: yaml
  label: Inflection.io Stats API
  slug: inflectionio-stats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/inflectionio/openapi/inflectionio-stats-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: inflection.io
  mta_sts: false
  mx: 6
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - atlassian
  - google
hosts:
- cert_expires: Jan 31 20:36:01 2027 GMT
  host: www.inflection.io
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Apr  2 23:59:59 2027 GMT
  host: docs.inflection.io
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jun 30 01:07:54 2027 GMT
  host: api.inflection.io
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Inflection.io Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Inflection.io, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Inflection.io
provider_slug: inflectionio
slug: inflectionio-domain-security
source_filename: inflectionio-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.inflection.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 31 20:36:01 2027 GMT\n  hsts: false\n- host: docs.inflection.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr  2 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.inflection.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 30 01:07:54 2027 GMT\n  hsts: null\ndomains:\n- domain: inflection.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - google\n  mx: 6\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/inflectionio/security/inflectionio-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Software-as-a-Service
- Marketing
- Marketing Automation
- Email Marketing
- Customer Data
- B2B
- Contacts
- MCP
- Agents
- Artificial Intelligence
- Customer Journey
- Webhook
- A2A
---
