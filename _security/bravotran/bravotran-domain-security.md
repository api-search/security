---
api_specs:
- filename: bravotran-authentication-api-openapi.yml
  format: yaml
  label: BravoTran Authentication API
  slug: bravotran-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bravotran/openapi/bravotran-authentication-api-openapi.yml
- filename: bravotran-events-api-openapi.yml
  format: yaml
  label: BravoTran Events API
  slug: bravotran-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bravotran/openapi/bravotran-events-api-openapi.yml
- filename: bravotran-jobs-api-openapi.yml
  format: yaml
  label: BravoTran Jobs API
  slug: bravotran-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bravotran/openapi/bravotran-jobs-api-openapi.yml
- filename: bravotran-orgs-api-openapi.yml
  format: yaml
  label: BravoTran Orgs API
  slug: bravotran-orgs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bravotran/openapi/bravotran-orgs-api-openapi.yml
- filename: bravotran-outbound-payables-invoices-api-openapi.yml
  format: yaml
  label: BravoTran Outbound Payables Invoices API
  slug: bravotran-outbound-payables-invoices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bravotran/openapi/bravotran-outbound-payables-invoices-api-openapi.yml
- filename: bravotran-payables-invoices-api-openapi.yml
  format: yaml
  label: BravoTran Payables Invoices API
  slug: bravotran-payables-invoices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bravotran/openapi/bravotran-payables-invoices-api-openapi.yml
- filename: bravotran-supporting-data-api-openapi.yml
  format: yaml
  label: BravoTran Supporting Data API
  slug: bravotran-supporting-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bravotran/openapi/bravotran-supporting-data-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-14'
    published: false
  dnssec: false
  domain: bravotran.com
  spf: true
hosts:
- cert_expires: Apr  6 23:59:59 2027 GMT
  host: www.bravotran.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: BravoTran Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for BravoTran, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: BravoTran
provider_slug: bravotran
slug: bravotran-domain-security
source_filename: bravotran-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-14'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.bravotran.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr  6 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: bravotran.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-14'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/bravotran/security/bravotran-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Freight Forwarding
- Logistics
- Accounts Payable
- Accounts Receivable
- Cash Application
- Invoice Automation
- Finance Automation
---
