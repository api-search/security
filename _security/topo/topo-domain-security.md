---
api_specs:
- filename: topo-accounts-api-openapi.yml
  format: yaml
  label: Topo Accounts API
  slug: topo-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/topo/openapi/topo-accounts-api-openapi.yml
- filename: topo-activities-api-openapi.yml
  format: yaml
  label: Topo Activities API
  slug: topo-activities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/topo/openapi/topo-activities-api-openapi.yml
- filename: topo-calls-api-openapi.yml
  format: yaml
  label: Topo Calls API
  slug: topo-calls-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/topo/openapi/topo-calls-api-openapi.yml
- filename: topo-contacts-api-openapi.yml
  format: yaml
  label: Topo Contacts API
  slug: topo-contacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/topo/openapi/topo-contacts-api-openapi.yml
- filename: topo-events-api-openapi.yml
  format: yaml
  label: Topo Events API
  slug: topo-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/topo/openapi/topo-events-api-openapi.yml
- filename: topo-me-api-openapi.yml
  format: yaml
  label: Topo Me API
  slug: topo-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/topo/openapi/topo-me-api-openapi.yml
- filename: topo-messages-api-openapi.yml
  format: yaml
  label: Topo Messages API
  slug: topo-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/topo/openapi/topo-messages-api-openapi.yml
- filename: topo-playbooks-api-openapi.yml
  format: yaml
  label: Topo Playbooks API
  slug: topo-playbooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/topo/openapi/topo-playbooks-api-openapi.yml
- filename: topo-search-api-openapi.yml
  format: yaml
  label: Topo Search API
  slug: topo-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/topo/openapi/topo-search-api-openapi.yml
- filename: topo-sequence-templates-api-openapi.yml
  format: yaml
  label: Topo Sequence Templates API
  slug: topo-sequence-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/topo/openapi/topo-sequence-templates-api-openapi.yml
- filename: topo-sequences-api-openapi.yml
  format: yaml
  label: Topo Sequences API
  slug: topo-sequences-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/topo/openapi/topo-sequences-api-openapi.yml
- filename: topo-signals-api-openapi.yml
  format: yaml
  label: Topo Signals API
  slug: topo-signals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/topo/openapi/topo-signals-api-openapi.yml
- filename: topo-tasks-api-openapi.yml
  format: yaml
  label: Topo Tasks API
  slug: topo-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/topo/openapi/topo-tasks-api-openapi.yml
- filename: topo-threads-api-openapi.yml
  format: yaml
  label: Topo Threads API
  slug: topo-threads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/topo/openapi/topo-threads-api-openapi.yml
- filename: topo-users-api-openapi.yml
  format: yaml
  label: Topo Users API
  slug: topo-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/topo/openapi/topo-users-api-openapi.yml
- filename: topo-webhooks-api-openapi.yml
  format: yaml
  label: Topo Webhooks API
  slug: topo-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/topo/openapi/topo-webhooks-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-24'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: topo.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - hubspot
hosts:
- cert_expires: Feb 24 13:44:49 2027 GMT
  host: www.topo.io
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Topo Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Topo, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Topo
provider_slug: topo
slug: topo-domain-security
source_filename: topo-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.topo.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 24 13:44:49 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: topo.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - hubspot\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/topo/security/topo-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Sales
- Sales Automation
- Outbound
- Prospecting
- Lead Generation
- Sales Engagement
- AI Agents
- MCP
- Webhook
---
