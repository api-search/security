---
api_specs:
- filename: synthetic-asset-accounts-api-openapi.yml
  format: yaml
  label: Synthetic Asset accounts API
  slug: synthetic-asset-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/synthetic/openapi/synthetic-asset-accounts-api-openapi.yml
- filename: synthetic-contracts-api-openapi.yml
  format: yaml
  label: Synthetic Contracts API
  slug: synthetic-contracts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/synthetic/openapi/synthetic-contracts-api-openapi.yml
- filename: synthetic-customers-api-openapi.yml
  format: yaml
  label: Synthetic Customers API
  slug: synthetic-customers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/synthetic/openapi/synthetic-customers-api-openapi.yml
- filename: synthetic-general-ledger-accounts-api-openapi.yml
  format: yaml
  label: Synthetic General ledger accounts API
  slug: synthetic-general-ledger-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/synthetic/openapi/synthetic-general-ledger-accounts-api-openapi.yml
- filename: synthetic-import-files-api-openapi.yml
  format: yaml
  label: Synthetic Import files API
  slug: synthetic-import-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/synthetic/openapi/synthetic-import-files-api-openapi.yml
- filename: synthetic-invoices-api-openapi.yml
  format: yaml
  label: Synthetic Invoices API
  slug: synthetic-invoices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/synthetic/openapi/synthetic-invoices-api-openapi.yml
- filename: synthetic-liability-accounts-api-openapi.yml
  format: yaml
  label: Synthetic Liability accounts API
  slug: synthetic-liability-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/synthetic/openapi/synthetic-liability-accounts-api-openapi.yml
- filename: synthetic-payments-api-openapi.yml
  format: yaml
  label: Synthetic Payments API
  slug: synthetic-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/synthetic/openapi/synthetic-payments-api-openapi.yml
- filename: synthetic-system-api-openapi.yml
  format: yaml
  label: Synthetic System API
  slug: synthetic-system-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/synthetic/openapi/synthetic-system-api-openapi.yml
- filename: synthetic-usage-api-openapi.yml
  format: yaml
  label: Synthetic Usage API
  slug: synthetic-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/synthetic/openapi/synthetic-usage-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-24'
    published: false
  dnssec: true
  dnssec_validated: false
  domain: synthetic.ai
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
- cert_expires: Feb  5 20:22:12 2027 GMT
  host: synthetic.ai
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
name: Synthetic Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Synthetic, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: Synthetic
provider_slug: synthetic
slug: synthetic-domain-security
source_filename: synthetic-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: synthetic.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  5 20:22:12 2027 GMT\n  hsts: false\ndomains:\n- domain: synthetic.ai\n  dnssec: true\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/synthetic/security/synthetic-domain-security.yml
summary_line: TLSv1.3 · DNSSEC · DMARC
tags:
- Accounting
- Billing
- Bookkeeping
- Invoicing
- Contracts
- Finance
- Usage-Based Billing
- Company
---
