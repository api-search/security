---
api_specs:
- filename: agile-crm-campaigns-api-openapi.yml
  format: yaml
  label: Agile CRM Campaigns API
  slug: agile-crm-campaigns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agile-crm/openapi/agile-crm-campaigns-api-openapi.yml
- filename: agile-crm-companies-api-openapi.yml
  format: yaml
  label: Agile CRM Companies API
  slug: agile-crm-companies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agile-crm/openapi/agile-crm-companies-api-openapi.yml
- filename: agile-crm-contacts-api-openapi.yml
  format: yaml
  label: Agile CRM Contacts API
  slug: agile-crm-contacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agile-crm/openapi/agile-crm-contacts-api-openapi.yml
- filename: agile-crm-deals-api-openapi.yml
  format: yaml
  label: Agile CRM Deals API
  slug: agile-crm-deals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agile-crm/openapi/agile-crm-deals-api-openapi.yml
- filename: agile-crm-documents-api-openapi.yml
  format: yaml
  label: Agile CRM Documents API
  slug: agile-crm-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agile-crm/openapi/agile-crm-documents-api-openapi.yml
- filename: agile-crm-events-api-openapi.yml
  format: yaml
  label: Agile CRM Events API
  slug: agile-crm-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agile-crm/openapi/agile-crm-events-api-openapi.yml
- filename: agile-crm-helpdesk-api-openapi.yml
  format: yaml
  label: Agile CRM HelpDesk API
  slug: agile-crm-helpdesk-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agile-crm/openapi/agile-crm-helpdesk-api-openapi.yml
- filename: agile-crm-notes-api-openapi.yml
  format: yaml
  label: Agile CRM Notes API
  slug: agile-crm-notes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agile-crm/openapi/agile-crm-notes-api-openapi.yml
- filename: agile-crm-tasks-api-openapi.yml
  format: yaml
  label: Agile CRM Tasks API
  slug: agile-crm-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agile-crm/openapi/agile-crm-tasks-api-openapi.yml
- filename: agile-crm-tracks-api-openapi.yml
  format: yaml
  label: Agile CRM Tracks API
  slug: agile-crm-tracks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agile-crm/openapi/agile-crm-tracks-api-openapi.yml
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
  domain: agilecrm.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 28 11:46:17 2027 GMT
  host: www.agilecrm.com
  hsts: false
  https: true
  https_record:
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Agile CRM Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Agile CRM, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Agile CRM
provider_slug: agile-crm
slug: agile-crm-domain-security
source_filename: agile-crm-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.agilecrm.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 28 11:46:17 2027 GMT\n  hsts: false\ndomains:\n- domain: agilecrm.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/agile-crm/security/agile-crm-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- CRM
- Sales Automation
- Marketing Automation
- Help Desk
- Small Business
- Contact Management
---
