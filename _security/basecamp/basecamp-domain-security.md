---
api_specs:
- filename: basecamp-webhooks-asyncapi.yml
  format: yaml
  label: Basecamp Webhooks
  slug: basecamp-webhooks
  spec_type: AsyncAPI
  url: https://artifacts.apis.io/basecamp/asyncapi/basecamp-webhooks-asyncapi.yml
- filename: basecamp-authorization-api-openapi.yml
  format: yaml
  label: Basecamp Authorization API
  slug: basecamp-authorization-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/basecamp/openapi/basecamp-authorization-api-openapi.yml
- filename: basecamp-campfires-api-openapi.yml
  format: yaml
  label: Basecamp Campfires API
  slug: basecamp-campfires-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/basecamp/openapi/basecamp-campfires-api-openapi.yml
- filename: basecamp-card-tables-api-openapi.yml
  format: yaml
  label: Basecamp Card Tables API
  slug: basecamp-card-tables-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/basecamp/openapi/basecamp-card-tables-api-openapi.yml
- filename: basecamp-comments-api-openapi.yml
  format: yaml
  label: Basecamp Comments API
  slug: basecamp-comments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/basecamp/openapi/basecamp-comments-api-openapi.yml
- filename: basecamp-documents-api-openapi.yml
  format: yaml
  label: Basecamp Documents API
  slug: basecamp-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/basecamp/openapi/basecamp-documents-api-openapi.yml
- filename: basecamp-identity-api-openapi.yml
  format: yaml
  label: Basecamp Identity API
  slug: basecamp-identity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/basecamp/openapi/basecamp-identity-api-openapi.yml
- filename: basecamp-messages-api-openapi.yml
  format: yaml
  label: Basecamp Messages API
  slug: basecamp-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/basecamp/openapi/basecamp-messages-api-openapi.yml
- filename: basecamp-people-api-openapi.yml
  format: yaml
  label: Basecamp People API
  slug: basecamp-people-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/basecamp/openapi/basecamp-people-api-openapi.yml
- filename: basecamp-projects-api-openapi.yml
  format: yaml
  label: Basecamp Projects API
  slug: basecamp-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/basecamp/openapi/basecamp-projects-api-openapi.yml
- filename: basecamp-recordings-api-openapi.yml
  format: yaml
  label: Basecamp Recordings API
  slug: basecamp-recordings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/basecamp/openapi/basecamp-recordings-api-openapi.yml
- filename: basecamp-schedule-entries-api-openapi.yml
  format: yaml
  label: Basecamp Schedule Entries API
  slug: basecamp-schedule-entries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/basecamp/openapi/basecamp-schedule-entries-api-openapi.yml
- filename: basecamp-schedules-api-openapi.yml
  format: yaml
  label: Basecamp Schedules API
  slug: basecamp-schedules-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/basecamp/openapi/basecamp-schedules-api-openapi.yml
- filename: basecamp-subscriptions-api-openapi.yml
  format: yaml
  label: Basecamp Subscriptions API
  slug: basecamp-subscriptions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/basecamp/openapi/basecamp-subscriptions-api-openapi.yml
- filename: basecamp-templates-api-openapi.yml
  format: yaml
  label: Basecamp Templates API
  slug: basecamp-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/basecamp/openapi/basecamp-templates-api-openapi.yml
- filename: basecamp-to-do-lists-api-openapi.yml
  format: yaml
  label: Basecamp To-Do Lists API
  slug: basecamp-to-do-lists-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/basecamp/openapi/basecamp-to-do-lists-api-openapi.yml
- filename: basecamp-to-dos-api-openapi.yml
  format: yaml
  label: Basecamp To-Dos API
  slug: basecamp-to-dos-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/basecamp/openapi/basecamp-to-dos-api-openapi.yml
- filename: basecamp-token-api-openapi.yml
  format: yaml
  label: Basecamp Token API
  slug: basecamp-token-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/basecamp/openapi/basecamp-token-api-openapi.yml
- filename: basecamp-uploads-api-openapi.yml
  format: yaml
  label: Basecamp Uploads API
  slug: basecamp-uploads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/basecamp/openapi/basecamp-uploads-api-openapi.yml
- filename: basecamp-webhooks-api-openapi.yml
  format: yaml
  label: Basecamp Webhooks API
  slug: basecamp-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/basecamp/openapi/basecamp-webhooks-api-openapi.yml
description: ''
domains:
- caa:
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  - 0 issue "ssl.com"
  - 0 issuewild "comodoca.com"
  - 0 issuewild "digicert.com; cansignhttpexchanges=yes"
  - 0 issuewild "letsencrypt.org"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-07'
    published: false
  dnssec: false
  domain: basecamp.com
  spf: true
- caa:
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  - 0 issue "ssl.com"
  - 0 issuewild "comodoca.com"
  - 0 issuewild "digicert.com; cansignhttpexchanges=yes"
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "pki.goog; cansignhttpexchanges=yes"
  dmarc: false
  dns_aid:
    checked: '2026-12-07'
    published: false
  dnssec: false
  domain: basecampapi.com
  spf: false
hosts:
- cert_expires: Feb  1 09:26:52 2027 GMT
  host: basecamp.com
  hsts: false
  https: true
  tls_version: TLSv1.3
- cert_expires: Feb 12 16:09:33 2027 GMT
  host: 3.basecampapi.com
  hsts: false
  https: true
  tls_version: TLSv1.3
- cert_expires: Feb  7 11:22:02 2027 GMT
  host: launchpad.37signals.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Basecamp Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Basecamp, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Basecamp
provider_slug: basecamp
slug: basecamp-domain-security
source_filename: basecamp-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-07'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: basecamp.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  1 09:26:52 2027 GMT\n  hsts: false\n- host: 3.basecampapi.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 12 16:09:33 2027 GMT\n  hsts: false\n- host: launchpad.37signals.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  7 11:22:02 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: basecamp.com\n  dnssec: false\n  caa:\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issue \"ssl.com\"\n  - 0 issuewild \"comodoca.com\"\n  - 0 issuewild \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issuewild \"letsencrypt.org\"\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-07'\n    published: false\n- domain: basecampapi.com\n  dnssec: false\n  caa:\n  - 0 issue \"\
  pki.goog; cansignhttpexchanges=yes\"\n  - 0 issue \"ssl.com\"\n  - 0 issuewild \"comodoca.com\"\n  - 0 issuewild \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"pki.goog; cansignhttpexchanges=yes\"\n  spf: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-07'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/basecamp/security/basecamp-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Collaboration
- Project Management
- REST
- Software-as-a-Service
- Team Communication
---
