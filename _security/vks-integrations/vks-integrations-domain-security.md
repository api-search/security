---
api_specs:
- filename: vks-integrations-guidebooks-api-openapi.yml
  format: yaml
  label: VKS Integrations Guidebooks API
  slug: vks-integrations-guidebooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vks-integrations/openapi/vks-integrations-guidebooks-api-openapi.yml
- filename: vks-integrations-operations-api-openapi.yml
  format: yaml
  label: VKS Integrations Operations API
  slug: vks-integrations-operations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vks-integrations/openapi/vks-integrations-operations-api-openapi.yml
- filename: vks-integrations-production-data-api-openapi.yml
  format: yaml
  label: VKS Integrations Production Data API
  slug: vks-integrations-production-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vks-integrations/openapi/vks-integrations-production-data-api-openapi.yml
- filename: vks-integrations-work-orders-api-openapi.yml
  format: yaml
  label: VKS Integrations Work Orders API
  slug: vks-integrations-work-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vks-integrations/openapi/vks-integrations-work-orders-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: vksapp.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
hosts:
- cert_expires: Jan  7 13:07:05 2027 GMT
  host: vksapp.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- host: api.vksapp.com
  https: false
  https_record:
    present: false
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: VKS Integrations Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for VKS Integrations, probed live across 2 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: VKS Integrations
provider_slug: vks-integrations
slug: vks-integrations-domain-security
source_filename: vks-integrations-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: vksapp.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan  7 13:07:05 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.vksapp.com\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: vksapp.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/vks-integrations/security/vks-integrations-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- ERP Integration
- Manufacturing
- MES
- Operations Management
- Quality Management
- Work Instructions
- Work Orders
---
