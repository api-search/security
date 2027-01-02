---
api_specs:
- filename: fixture-accounts-api-openapi.yml
  format: yaml
  label: Fixture Accounts API
  slug: fixture-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fixture/openapi/fixture-accounts-api-openapi.yml
- filename: fixture-activities-api-openapi.yml
  format: yaml
  label: Fixture Activities API
  slug: fixture-activities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fixture/openapi/fixture-activities-api-openapi.yml
- filename: fixture-contacts-api-openapi.yml
  format: yaml
  label: Fixture Contacts API
  slug: fixture-contacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fixture/openapi/fixture-contacts-api-openapi.yml
- filename: fixture-deals-api-openapi.yml
  format: yaml
  label: Fixture Deals API
  slug: fixture-deals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fixture/openapi/fixture-deals-api-openapi.yml
- filename: fixture-fixture-api-api-openapi.yml
  format: yaml
  label: Fixture API
  slug: fixture-fixture-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fixture/openapi/fixture-fixture-api-api-openapi.yml
- filename: fixture-leads-api-openapi.yml
  format: yaml
  label: Fixture Leads API
  slug: fixture-leads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fixture/openapi/fixture-leads-api-openapi.yml
- filename: fixture-notes-api-openapi.yml
  format: yaml
  label: Fixture Notes API
  slug: fixture-notes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fixture/openapi/fixture-notes-api-openapi.yml
- filename: fixture-pipelines-api-openapi.yml
  format: yaml
  label: Fixture Pipelines API
  slug: fixture-pipelines-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fixture/openapi/fixture-pipelines-api-openapi.yml
- filename: fixture-task-statuses-api-openapi.yml
  format: yaml
  label: Fixture Task Statuses API
  slug: fixture-task-statuses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fixture/openapi/fixture-task-statuses-api-openapi.yml
- filename: fixture-tasks-api-openapi.yml
  format: yaml
  label: Fixture Tasks API
  slug: fixture-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fixture/openapi/fixture-tasks-api-openapi.yml
- filename: fixture-users-api-openapi.yml
  format: yaml
  label: Fixture Users API
  slug: fixture-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fixture/openapi/fixture-users-api-openapi.yml
- filename: fixture-custom-fields-api-openapi.yml
  format: yaml
  label: Fixture Custom Fields API
  slug: fixture-custom-fields-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fixture/openapi/fixture-custom-fields-api-openapi.yml
- filename: fixture-lead-lists-api-openapi.yml
  format: yaml
  label: Fixture Lead Lists API
  slug: fixture-lead-lists-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fixture/openapi/fixture-lead-lists-api-openapi.yml
- filename: fixture-reporting-api-openapi.yml
  format: yaml
  label: Fixture Reporting API
  slug: fixture-reporting-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fixture/openapi/fixture-reporting-api-openapi.yml
- filename: fixture-event-subscriptions-api-openapi.yml
  format: yaml
  label: Fixture Event Subscriptions API
  slug: fixture-event-subscriptions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fixture/openapi/fixture-event-subscriptions-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-19'
    published: false
  dnssec: false
  domain: fixture.ai
  spf: false
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-19'
    published: false
  dnssec: false
  domain: fixture.app
  spf: true
hosts:
- cert_expires: Mar  3 19:06:51 2027 GMT
  host: www.fixture.ai
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
- cert_expires: Feb 23 21:20:25 2027 GMT
  host: fixture.app
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
- cert_expires: Feb  6 18:13:35 2027 GMT
  host: beta-api.fixture.app
  hsts: null
  https: true
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Fixture Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Fixture, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: Fixture
provider_slug: fixture
slug: fixture-domain-security
source_filename: fixture-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-19'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.fixture.ai\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  3 19:06:51 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: fixture.app\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 23 21:20:25 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: beta-api.fixture.app\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  6 18:13:35 2027 GMT\n  hsts: null\ndomains:\n- domain: fixture.ai\n  dnssec: false\n  caa: []\n  spf: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-19'\n    published: false\n- domain: fixture.app\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-19'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/fixture/security/fixture-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- CRM
- Sales
- B2B
- Artificial Intelligence
- Agents
- MCP
---
