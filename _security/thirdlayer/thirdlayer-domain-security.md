---
api_specs:
- filename: thirdlayer-agents-api-openapi.yml
  format: yaml
  label: ThirdLayer Agents API
  slug: thirdlayer-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thirdlayer/openapi/thirdlayer-agents-api-openapi.yml
- filename: thirdlayer-cards-api-openapi.yml
  format: yaml
  label: ThirdLayer Cards API
  slug: thirdlayer-cards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thirdlayer/openapi/thirdlayer-cards-api-openapi.yml
- filename: thirdlayer-datasets-api-openapi.yml
  format: yaml
  label: ThirdLayer Datasets API
  slug: thirdlayer-datasets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thirdlayer/openapi/thirdlayer-datasets-api-openapi.yml
- filename: thirdlayer-identity-api-openapi.yml
  format: yaml
  label: ThirdLayer Identity API
  slug: thirdlayer-identity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thirdlayer/openapi/thirdlayer-identity-api-openapi.yml
- filename: thirdlayer-knowledge-api-openapi.yml
  format: yaml
  label: ThirdLayer Knowledge API
  slug: thirdlayer-knowledge-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thirdlayer/openapi/thirdlayer-knowledge-api-openapi.yml
- filename: thirdlayer-objects-api-openapi.yml
  format: yaml
  label: ThirdLayer Objects API
  slug: thirdlayer-objects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thirdlayer/openapi/thirdlayer-objects-api-openapi.yml
- filename: thirdlayer-observations-api-openapi.yml
  format: yaml
  label: ThirdLayer Observations API
  slug: thirdlayer-observations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thirdlayer/openapi/thirdlayer-observations-api-openapi.yml
- filename: thirdlayer-pending-actions-api-openapi.yml
  format: yaml
  label: ThirdLayer Pending Actions API
  slug: thirdlayer-pending-actions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thirdlayer/openapi/thirdlayer-pending-actions-api-openapi.yml
- filename: thirdlayer-records-api-openapi.yml
  format: yaml
  label: ThirdLayer Records API
  slug: thirdlayer-records-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thirdlayer/openapi/thirdlayer-records-api-openapi.yml
- filename: thirdlayer-scopes-api-openapi.yml
  format: yaml
  label: ThirdLayer Scopes API
  slug: thirdlayer-scopes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thirdlayer/openapi/thirdlayer-scopes-api-openapi.yml
- filename: thirdlayer-sql-api-openapi.yml
  format: yaml
  label: ThirdLayer SQL API
  slug: thirdlayer-sql-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thirdlayer/openapi/thirdlayer-sql-api-openapi.yml
- filename: thirdlayer-views-api-openapi.yml
  format: yaml
  label: ThirdLayer Views API
  slug: thirdlayer-views-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thirdlayer/openapi/thirdlayer-views-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-24'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: thirdlayer.inc
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  6 10:50:18 2027 GMT
  host: thirdlayer.inc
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
name: ThirdLayer Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for ThirdLayer, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: ThirdLayer
provider_slug: thirdlayer
slug: thirdlayer-domain-security
source_filename: thirdlayer-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: thirdlayer.inc\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  6 10:50:18 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: thirdlayer.inc\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/thirdlayer/security/thirdlayer-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Artificial Intelligence
- AI Agents
- Workflow Automation
- Knowledge Management
- MCP
- Productivity
---
