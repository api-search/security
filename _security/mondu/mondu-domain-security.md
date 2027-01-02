---
api_specs:
- filename: mondu-buyers-api-openapi.yml
  format: yaml
  label: Mondu Buyers API
  slug: mondu-buyers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mondu/openapi/mondu-buyers-api-openapi.yml
- filename: mondu-factoring-api-openapi.yml
  format: yaml
  label: Mondu Factoring API
  slug: mondu-factoring-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mondu/openapi/mondu-factoring-api-openapi.yml
- filename: mondu-invoices-api-openapi.yml
  format: yaml
  label: Mondu Invoices API
  slug: mondu-invoices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mondu/openapi/mondu-invoices-api-openapi.yml
- filename: mondu-orders-api-openapi.yml
  format: yaml
  label: Mondu Orders API
  slug: mondu-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mondu/openapi/mondu-orders-api-openapi.yml
- filename: mondu-payouts-api-openapi.yml
  format: yaml
  label: Mondu Payouts API
  slug: mondu-payouts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mondu/openapi/mondu-payouts-api-openapi.yml
- filename: mondu-sellers-api-openapi.yml
  format: yaml
  label: Mondu Sellers API
  slug: mondu-sellers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mondu/openapi/mondu-sellers-api-openapi.yml
- filename: mondu-trade-account-api-openapi.yml
  format: yaml
  label: Mondu Trade account API
  slug: mondu-trade-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mondu/openapi/mondu-trade-account-api-openapi.yml
- filename: mondu-webhooks-api-openapi.yml
  format: yaml
  label: Mondu Webhooks API
  slug: mondu-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mondu/openapi/mondu-webhooks-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-19'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: mondu.ai
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - apple
  - atlassian
  - docusign
  - google
  - slack
hosts:
- cert_expires: Jan 27 09:47:31 2027 GMT
  host: www.mondu.ai
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Mondu Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Mondu, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Mondu
provider_slug: mondu
slug: mondu-domain-security
source_filename: mondu-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-19'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.mondu.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 27 09:47:31 2027 GMT\n  hsts: false\ndomains:\n- domain: mondu.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - apple\n  - atlassian\n  - docusign\n  - google\n  - slack\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-19'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/mondu/security/mondu-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
---
