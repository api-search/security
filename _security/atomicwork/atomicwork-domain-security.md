---
api_specs:
- filename: atomicwork-assets-api-openapi.yml
  format: yaml
  label: Atomicwork Assets API
  slug: atomicwork-assets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/atomicwork/openapi/atomicwork-assets-api-openapi.yml
- filename: atomicwork-businesshourconfig-api-openapi.yml
  format: yaml
  label: Atomicwork Business Hour Config API
  slug: atomicwork-businesshourconfig-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/atomicwork/openapi/atomicwork-businesshourconfig-api-openapi.yml
- filename: atomicwork-entities-api-openapi.yml
  format: yaml
  label: Atomicwork Entities API
  slug: atomicwork-entities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/atomicwork/openapi/atomicwork-entities-api-openapi.yml
- filename: atomicwork-forms-api-openapi.yml
  format: yaml
  label: Atomicwork Forms API
  slug: atomicwork-forms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/atomicwork/openapi/atomicwork-forms-api-openapi.yml
- filename: atomicwork-problems-api-openapi.yml
  format: yaml
  label: Atomicwork Problems API
  slug: atomicwork-problems-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/atomicwork/openapi/atomicwork-problems-api-openapi.yml
- filename: atomicwork-requests-api-openapi.yml
  format: yaml
  label: Atomicwork Requests API
  slug: atomicwork-requests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/atomicwork/openapi/atomicwork-requests-api-openapi.yml
- filename: atomicwork-tags-api-openapi.yml
  format: yaml
  label: Atomicwork Tags API
  slug: atomicwork-tags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/atomicwork/openapi/atomicwork-tags-api-openapi.yml
- filename: atomicwork-users-api-openapi.yml
  format: yaml
  label: Atomicwork Users API
  slug: atomicwork-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/atomicwork/openapi/atomicwork-users-api-openapi.yml
- filename: atomicwork-workflows-api-openapi.yml
  format: yaml
  label: Atomicwork Workflows API
  slug: atomicwork-workflows-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/atomicwork/openapi/atomicwork-workflows-api-openapi.yml
- filename: atomicwork-workspaces-api-openapi.yml
  format: yaml
  label: Atomicwork Workspaces API
  slug: atomicwork-workspaces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/atomicwork/openapi/atomicwork-workspaces-api-openapi.yml
- filename: atomicwork-assignees-api-openapi.yml
  format: yaml
  label: Atomicwork Assignees API
  slug: atomicwork-assignees-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/atomicwork/openapi/atomicwork-assignees-api-openapi.yml
- filename: atomicwork-importjobs-api-openapi.yml
  format: yaml
  label: Atomicwork Import Jobs API
  slug: atomicwork-importjobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/atomicwork/openapi/atomicwork-importjobs-api-openapi.yml
- filename: atomicwork-access-management-api-openapi.yml
  format: yaml
  label: Atomicwork Access Management API
  slug: atomicwork-access-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/atomicwork/openapi/atomicwork-access-management-api-openapi.yml
- filename: atomicwork-agent-groups-api-openapi.yml
  format: yaml
  label: Atomicwork Agent Groups API
  slug: atomicwork-agent-groups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/atomicwork/openapi/atomicwork-agent-groups-api-openapi.yml
- filename: atomicwork-audit-logs-api-openapi.yml
  format: yaml
  label: Atomicwork Audit Logs API
  slug: atomicwork-audit-logs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/atomicwork/openapi/atomicwork-audit-logs-api-openapi.yml
- filename: atomicwork-change-management-api-openapi.yml
  format: yaml
  label: Atomicwork Change Management API
  slug: atomicwork-change-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/atomicwork/openapi/atomicwork-change-management-api-openapi.yml
- filename: atomicwork-custom-objects-api-openapi.yml
  format: yaml
  label: Atomicwork Custom Objects API
  slug: atomicwork-custom-objects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/atomicwork/openapi/atomicwork-custom-objects-api-openapi.yml
- filename: atomicwork-service-catalog-api-openapi.yml
  format: yaml
  label: Atomicwork Service Catalog API
  slug: atomicwork-service-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/atomicwork/openapi/atomicwork-service-catalog-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: atomicwork.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - google
  - microsoft
  - openai
  - postman
  - slack
hosts:
- cert_expires: Feb 21 22:54:49 2027 GMT
  host: www.atomicwork.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Jun 22 08:10:57 2027 GMT
  host: developers.atomicwork.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Atomicwork Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Atomicwork, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Atomicwork
provider_slug: atomicwork
slug: atomicwork-domain-security
source_filename: atomicwork-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.atomicwork.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 21 22:54:49 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: developers.atomicwork.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 22 08:10:57 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: atomicwork.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - apple\n  - google\n  - microsoft\n  - openai\n  - postman\n  - slack\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/atomicwork/security/atomicwork-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Service Management
- ITSM
- ESM
- IT Service Desk
- Identity Governance
- Asset Management
- AI Agents
- MCP
- Enterprise
---
