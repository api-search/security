---
api_specs:
- filename: microsoft-dynamics-365-sales-accounts-api-openapi.yml
  format: yaml
  label: Microsoft Dynamics 365 Sales Accounts API
  slug: microsoft-dynamics-365-sales-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-dynamics-365-sales/openapi/microsoft-dynamics-365-sales-accounts-api-openapi.yml
- filename: microsoft-dynamics-365-sales-batch-api-openapi.yml
  format: yaml
  label: Microsoft Dynamics 365 Sales $batch API
  slug: microsoft-dynamics-365-sales-batch-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-dynamics-365-sales/openapi/microsoft-dynamics-365-sales-batch-api-openapi.yml
- filename: microsoft-dynamics-365-sales-contacts-api-openapi.yml
  format: yaml
  label: Microsoft Dynamics 365 Sales Contacts API
  slug: microsoft-dynamics-365-sales-contacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-dynamics-365-sales/openapi/microsoft-dynamics-365-sales-contacts-api-openapi.yml
- filename: microsoft-dynamics-365-sales-invoices-api-openapi.yml
  format: yaml
  label: Microsoft Dynamics 365 Sales Invoices API
  slug: microsoft-dynamics-365-sales-invoices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-dynamics-365-sales/openapi/microsoft-dynamics-365-sales-invoices-api-openapi.yml
- filename: microsoft-dynamics-365-sales-leads-api-openapi.yml
  format: yaml
  label: Microsoft Dynamics 365 Sales Leads API
  slug: microsoft-dynamics-365-sales-leads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-dynamics-365-sales/openapi/microsoft-dynamics-365-sales-leads-api-openapi.yml
- filename: microsoft-dynamics-365-sales-opportunities-api-openapi.yml
  format: yaml
  label: Microsoft Dynamics 365 Sales Opportunities API
  slug: microsoft-dynamics-365-sales-opportunities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-dynamics-365-sales/openapi/microsoft-dynamics-365-sales-opportunities-api-openapi.yml
- filename: microsoft-dynamics-365-sales-products-api-openapi.yml
  format: yaml
  label: Microsoft Dynamics 365 Sales Products API
  slug: microsoft-dynamics-365-sales-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-dynamics-365-sales/openapi/microsoft-dynamics-365-sales-products-api-openapi.yml
- filename: microsoft-dynamics-365-sales-quotes-api-openapi.yml
  format: yaml
  label: Microsoft Dynamics 365 Sales Quotes API
  slug: microsoft-dynamics-365-sales-quotes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-dynamics-365-sales/openapi/microsoft-dynamics-365-sales-quotes-api-openapi.yml
- filename: microsoft-dynamics-365-sales-tasks-api-openapi.yml
  format: yaml
  label: Microsoft Dynamics 365 Sales Tasks API
  slug: microsoft-dynamics-365-sales-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-dynamics-365-sales/openapi/microsoft-dynamics-365-sales-tasks-api-openapi.yml
- filename: microsoft-dynamics-365-sales-sales-orders-api-openapi.yml
  format: yaml
  label: Microsoft Dynamics 365 Sales Sales Orders API
  slug: microsoft-dynamics-365-sales-sales-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-dynamics-365-sales/openapi/microsoft-dynamics-365-sales-sales-orders-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 contactemail "caarecordaware@microsoft.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: microsoft.com
  mta_sts: true
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: true
  txt_verifications:
  - anthropic
  - atlassian
  - docusign
  - facebook
  - google
  - hubspot
  - microsoft
  - openai
  - zoom
hosts:
- cert_expires: Jan 17 19:55:21 2027 GMT
  host: www.microsoft.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Apr  8 00:23:13 2027 GMT
  host: learn.microsoft.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Microsoft Dynamics 365 Sales Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Microsoft Dynamics 365 Sales, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Microsoft Dynamics 365 Sales
provider_slug: microsoft-dynamics-365-sales
slug: microsoft-dynamics-365-sales-domain-security
source_filename: microsoft-dynamics-365-sales-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.microsoft.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 17 19:55:21 2027 GMT\n  hsts: false\n- host: learn.microsoft.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr  8 00:23:13 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: microsoft.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 contactemail \"caarecordaware@microsoft.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - atlassian\n  - docusign\n  - facebook\n  - google\n  - hubspot\n  - microsoft\n  - openai\n  - zoom\n  mx: 1\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/microsoft-dynamics-365-sales/security/microsoft-dynamics-365-sales-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- CRM
- Sales
- Dynamics 365
- Microsoft
- Dataverse
- OData
- Sales Automation
---
