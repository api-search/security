---
api_specs:
- filename: soraban-advisors-api-openapi.yml
  format: yaml
  label: Soraban Advisors API
  slug: soraban-advisors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/soraban/openapi/soraban-advisors-api-openapi.yml
- filename: soraban-clients-api-openapi.yml
  format: yaml
  label: Soraban Clients API
  slug: soraban-clients-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/soraban/openapi/soraban-clients-api-openapi.yml
- filename: soraban-documents-api-openapi.yml
  format: yaml
  label: Soraban Documents API
  slug: soraban-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/soraban/openapi/soraban-documents-api-openapi.yml
- filename: soraban-entities-api-openapi.yml
  format: yaml
  label: Soraban Entities API
  slug: soraban-entities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/soraban/openapi/soraban-entities-api-openapi.yml
- filename: soraban-entity-firm-roles-api-openapi.yml
  format: yaml
  label: Soraban Entity firm roles API
  slug: soraban-entity-firm-roles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/soraban/openapi/soraban-entity-firm-roles-api-openapi.yml
- filename: soraban-entity-tags-api-openapi.yml
  format: yaml
  label: Soraban Entity tags API
  slug: soraban-entity-tags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/soraban/openapi/soraban-entity-tags-api-openapi.yml
- filename: soraban-entity-users-api-openapi.yml
  format: yaml
  label: Soraban Entity users API
  slug: soraban-entity-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/soraban/openapi/soraban-entity-users-api-openapi.yml
- filename: soraban-firm-roles-api-openapi.yml
  format: yaml
  label: Soraban Firm roles API
  slug: soraban-firm-roles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/soraban/openapi/soraban-firm-roles-api-openapi.yml
- filename: soraban-questionnaires-api-openapi.yml
  format: yaml
  label: Soraban Questionnaires API
  slug: soraban-questionnaires-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/soraban/openapi/soraban-questionnaires-api-openapi.yml
- filename: soraban-tax-returns-api-openapi.yml
  format: yaml
  label: Soraban Tax returns API
  slug: soraban-tax-returns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/soraban/openapi/soraban-tax-returns-api-openapi.yml
- filename: soraban-webhooks-api-openapi.yml
  format: yaml
  label: Soraban Webhooks API
  slug: soraban-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/soraban/openapi/soraban-webhooks-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-23'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: soraban.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - apple
  - google
  - microsoft
hosts:
- cert_expires: Feb 10 00:09:16 2027 GMT
  host: www.soraban.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Soraban Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Soraban, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Soraban
provider_slug: soraban
slug: soraban-domain-security
source_filename: soraban-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.soraban.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 10 00:09:16 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: soraban.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - apple\n  - google\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-23'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/soraban/security/soraban-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Tax
- Accounting
- Tax Preparation
- Workflow Automation
- Webhook
- Artificial Intelligence
- Document Management
- Fintech
---
