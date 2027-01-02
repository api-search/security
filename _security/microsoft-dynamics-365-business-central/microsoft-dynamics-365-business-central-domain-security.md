---
api_specs:
- filename: microsoft-dynamics-365-business-central-companies-api-openapi.yml
  format: yaml
  label: Microsoft Dynamics 365 Business Central Companies API
  slug: microsoft-dynamics-365-business-central-companies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-dynamics-365-business-central/openapi/microsoft-dynamics-365-business-central-companies-api-openapi.yml
- filename: microsoft-dynamics-365-business-central-customers-api-openapi.yml
  format: yaml
  label: Microsoft Dynamics 365 Business Central Customers API
  slug: microsoft-dynamics-365-business-central-customers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-dynamics-365-business-central/openapi/microsoft-dynamics-365-business-central-customers-api-openapi.yml
- filename: microsoft-dynamics-365-business-central-items-api-openapi.yml
  format: yaml
  label: Microsoft Dynamics 365 Business Central Items API
  slug: microsoft-dynamics-365-business-central-items-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-dynamics-365-business-central/openapi/microsoft-dynamics-365-business-central-items-api-openapi.yml
- filename: microsoft-dynamics-365-business-central-vendors-api-openapi.yml
  format: yaml
  label: Microsoft Dynamics 365 Business Central Vendors API
  slug: microsoft-dynamics-365-business-central-vendors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-dynamics-365-business-central/openapi/microsoft-dynamics-365-business-central-vendors-api-openapi.yml
- filename: microsoft-dynamics-365-business-central-purchase-orders-api-openapi.yml
  format: yaml
  label: Microsoft Dynamics 365 Business Central Purchase Orders API
  slug: microsoft-dynamics-365-business-central-purchase-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-dynamics-365-business-central/openapi/microsoft-dynamics-365-business-central-purchase-orders-api-openapi.yml
- filename: microsoft-dynamics-365-business-central-sales-invoices-api-openapi.yml
  format: yaml
  label: Microsoft Dynamics 365 Business Central Sales Invoices API
  slug: microsoft-dynamics-365-business-central-sales-invoices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-dynamics-365-business-central/openapi/microsoft-dynamics-365-business-central-sales-invoices-api-openapi.yml
- filename: microsoft-dynamics-365-business-central-sales-orders-api-openapi.yml
  format: yaml
  label: Microsoft Dynamics 365 Business Central Sales Orders API
  slug: microsoft-dynamics-365-business-central-sales-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-dynamics-365-business-central/openapi/microsoft-dynamics-365-business-central-sales-orders-api-openapi.yml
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
  domain: dynamics.com
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - globalsign
  - google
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
- cert_expires: Feb 12 10:02:15 2027 GMT
  host: api.businesscentral.dynamics.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Microsoft Dynamics 365 Business Central Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Microsoft Dynamics 365 Business Central, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Microsoft Dynamics 365 Business Central
provider_slug: microsoft-dynamics-365-business-central
slug: microsoft-dynamics-365-business-central-domain-security
source_filename: microsoft-dynamics-365-business-central-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.microsoft.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 17 19:55:21 2027 GMT\n  hsts: false\n- host: learn.microsoft.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr  8 00:23:13 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.businesscentral.dynamics.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 12 10:02:15 2027 GMT\n  hsts: null\ndomains:\n- domain: microsoft.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 contactemail \"caarecordaware@microsoft.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - atlassian\n  - docusign\n  - facebook\n  - google\n  - hubspot\n  - microsoft\n  - openai\n  - zoom\n  mx: 1\n  null_mx: false\n  mta_sts: true\n\
  \  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: dynamics.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 contactemail \"caarecordaware@microsoft.com\"\n  spf: false\n  txt_verifications:\n  - globalsign\n  - google\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/microsoft-dynamics-365-business-central/security/microsoft-dynamics-365-business-central-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- ERP
- Cloud ERP
- Finance
- Accounting
- Supply Chain
- Small Business
- Mid-Market
- Microsoft Dynamics 365
---
