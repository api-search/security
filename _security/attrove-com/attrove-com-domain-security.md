---
api_specs:
- filename: attrove-com-a2a-api-openapi.yml
  format: yaml
  label: Attrove A2A API
  slug: attrove-com-a2a-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/attrove-com/openapi/attrove-com-a2a-api-openapi.yml
- filename: attrove-com-calendars-api-openapi.yml
  format: yaml
  label: Attrove Calendars API
  slug: attrove-com-calendars-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/attrove-com/openapi/attrove-com-calendars-api-openapi.yml
- filename: attrove-com-conversations-api-openapi.yml
  format: yaml
  label: Attrove Conversations API
  slug: attrove-com-conversations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/attrove-com/openapi/attrove-com-conversations-api-openapi.yml
- filename: attrove-com-entities-api-openapi.yml
  format: yaml
  label: Attrove Entities API
  slug: attrove-com-entities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/attrove-com/openapi/attrove-com-entities-api-openapi.yml
- filename: attrove-com-events-api-openapi.yml
  format: yaml
  label: Attrove Events API
  slug: attrove-com-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/attrove-com/openapi/attrove-com-events-api-openapi.yml
- filename: attrove-com-integrations-api-openapi.yml
  format: yaml
  label: Attrove Integrations API
  slug: attrove-com-integrations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/attrove-com/openapi/attrove-com-integrations-api-openapi.yml
- filename: attrove-com-meetings-api-openapi.yml
  format: yaml
  label: Attrove Meetings API
  slug: attrove-com-meetings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/attrove-com/openapi/attrove-com-meetings-api-openapi.yml
- filename: attrove-com-messages-api-openapi.yml
  format: yaml
  label: Attrove Messages API
  slug: attrove-com-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/attrove-com/openapi/attrove-com-messages-api-openapi.yml
- filename: attrove-com-notes-api-openapi.yml
  format: yaml
  label: Attrove Notes API
  slug: attrove-com-notes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/attrove-com/openapi/attrove-com-notes-api-openapi.yml
- filename: attrove-com-push-api-openapi.yml
  format: yaml
  label: Attrove Push API
  slug: attrove-com-push-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/attrove-com/openapi/attrove-com-push-api-openapi.yml
- filename: attrove-com-query-metered-api-openapi.yml
  format: yaml
  label: Attrove Query (Metered) API
  slug: attrove-com-query-metered-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/attrove-com/openapi/attrove-com-query-metered-api-openapi.yml
- filename: attrove-com-search-metered-api-openapi.yml
  format: yaml
  label: Attrove Search (Metered) API
  slug: attrove-com-search-metered-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/attrove-com/openapi/attrove-com-search-metered-api-openapi.yml
- filename: attrove-com-settings-api-openapi.yml
  format: yaml
  label: Attrove Settings API
  slug: attrove-com-settings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/attrove-com/openapi/attrove-com-settings-api-openapi.yml
- filename: attrove-com-threads-api-openapi.yml
  format: yaml
  label: Attrove Threads API
  slug: attrove-com-threads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/attrove-com/openapi/attrove-com-threads-api-openapi.yml
- filename: attrove-com-users-api-openapi.yml
  format: yaml
  label: Attrove Users API
  slug: attrove-com-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/attrove-com/openapi/attrove-com-users-api-openapi.yml
- filename: attrove-com-webhooks-api-openapi.yml
  format: yaml
  label: Attrove Webhooks API
  slug: attrove-com-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/attrove-com/openapi/attrove-com-webhooks-api-openapi.yml
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: attrove.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
  - openai
hosts:
- cert_expires: Feb  3 19:24:21 2027 GMT
  host: attrove.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Mar 20 23:59:59 2027 GMT
  host: api.attrove.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- host: 0.0.0.0
  https: false
  https_record:
    present: false
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Attrove Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Attrove, probed live across 3 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Attrove
provider_slug: attrove-com
slug: attrove-com-domain-security
source_filename: attrove-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: attrove.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  3 19:24:21 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.attrove.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 20 23:59:59 2027 GMT\n  hsts: null\n- host: 0.0.0.0\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: attrove.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  - microsoft\n  - openai\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/attrove-com/security/attrove-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Commitments
- Workflows
- Automation
- Integration
- Monitoring
---
