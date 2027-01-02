---
api_specs:
- filename: declararfacil-com-aeat-api-openapi.yml
  format: yaml
  label: Declarar Fácil Aeat API
  slug: declararfacil-com-aeat-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/declararfacil-com/openapi/declararfacil-com-aeat-api-openapi.yml
- filename: declararfacil-com-agent-api-openapi.yml
  format: yaml
  label: Declarar Fácil Agent API
  slug: declararfacil-com-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/declararfacil-com/openapi/declararfacil-com-agent-api-openapi.yml
- filename: declararfacil-com-bank-expenses-api-openapi.yml
  format: yaml
  label: Declarar Fácil Bank Expenses API
  slug: declararfacil-com-bank-expenses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/declararfacil-com/openapi/declararfacil-com-bank-expenses-api-openapi.yml
- filename: declararfacil-com-bank-income-api-openapi.yml
  format: yaml
  label: Declarar Fácil Bank Income API
  slug: declararfacil-com-bank-income-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/declararfacil-com/openapi/declararfacil-com-bank-income-api-openapi.yml
- filename: declararfacil-com-clients-api-openapi.yml
  format: yaml
  label: Declarar Fácil Clients API
  slug: declararfacil-com-clients-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/declararfacil-com/openapi/declararfacil-com-clients-api-openapi.yml
- filename: declararfacil-com-dashboard-api-openapi.yml
  format: yaml
  label: Declarar Fácil Dashboard API
  slug: declararfacil-com-dashboard-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/declararfacil-com/openapi/declararfacil-com-dashboard-api-openapi.yml
- filename: declararfacil-com-forms-api-openapi.yml
  format: yaml
  label: Declarar Fácil Forms API
  slug: declararfacil-com-forms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/declararfacil-com/openapi/declararfacil-com-forms-api-openapi.yml
- filename: declararfacil-com-historical-api-openapi.yml
  format: yaml
  label: Declarar Fácil Historical API
  slug: declararfacil-com-historical-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/declararfacil-com/openapi/declararfacil-com-historical-api-openapi.yml
- filename: declararfacil-com-invoices-api-openapi.yml
  format: yaml
  label: Declarar Fácil Invoices API
  slug: declararfacil-com-invoices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/declararfacil-com/openapi/declararfacil-com-invoices-api-openapi.yml
- filename: declararfacil-com-manual-expenses-api-openapi.yml
  format: yaml
  label: Declarar Fácil Manual Expenses API
  slug: declararfacil-com-manual-expenses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/declararfacil-com/openapi/declararfacil-com-manual-expenses-api-openapi.yml
- filename: declararfacil-com-tax-periods-api-openapi.yml
  format: yaml
  label: Declarar Fácil Tax Periods API
  slug: declararfacil-com-tax-periods-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/declararfacil-com/openapi/declararfacil-com-tax-periods-api-openapi.yml
- filename: declararfacil-com-user-api-openapi.yml
  format: yaml
  label: Declarar Fácil User API
  slug: declararfacil-com-user-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/declararfacil-com/openapi/declararfacil-com-user-api-openapi.yml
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
  domain: declararfacil.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Jan 31 01:49:21 2027 GMT
  host: declararfacil.com
  hsts: false
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Declarar Fácil Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Declarar Fácil, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Declarar Fácil
provider_slug: declararfacil-com
slug: declararfacil-com-domain-security
source_filename: declararfacil-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: declararfacil.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 31 01:49:21 2027 GMT\n  hsts: false\ndomains:\n- domain: declararfacil.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/declararfacil-com/security/declararfacil-com-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Finance
- Accounting
- Tax
- Automation
- Artificial Intelligence
---
