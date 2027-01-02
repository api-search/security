---
api_specs:
- filename: customeros-billing-api-api-openapi.yml
  format: yaml
  label: CustomerOS Billing API
  slug: customeros-billing-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/customeros/openapi/customeros-billing-api-api-openapi.yml
- filename: customeros-customerbase-api-api-openapi.yml
  format: yaml
  label: CustomerOS CustomerBASE API
  slug: customeros-customerbase-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/customeros/openapi/customeros-customerbase-api-api-openapi.yml
- filename: customeros-domains-api-openapi.yml
  format: yaml
  label: CustomerOS Domains API
  slug: customeros-domains-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/customeros/openapi/customeros-domains-api-openapi.yml
- filename: customeros-email-verification-api-openapi.yml
  format: yaml
  label: CustomerOS Email Verification API
  slug: customeros-email-verification-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/customeros/openapi/customeros-email-verification-api-openapi.yml
- filename: customeros-enrichment-api-api-openapi.yml
  format: yaml
  label: CustomerOS Enrichment API
  slug: customeros-enrichment-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/customeros/openapi/customeros-enrichment-api-api-openapi.yml
- filename: customeros-flows-api-openapi.yml
  format: yaml
  label: CustomerOS Flows API
  slug: customeros-flows-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/customeros/openapi/customeros-flows-api-openapi.yml
- filename: customeros-ip-intelligence-api-openapi.yml
  format: yaml
  label: CustomerOS IP Intelligence API
  slug: customeros-ip-intelligence-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/customeros/openapi/customeros-ip-intelligence-api-openapi.yml
- filename: customeros-mailboxes-api-openapi.yml
  format: yaml
  label: CustomerOS Mailboxes API
  slug: customeros-mailboxes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/customeros/openapi/customeros-mailboxes-api-openapi.yml
- filename: customeros-outreach-api-openapi.yml
  format: yaml
  label: CustomerOS Outreach API
  slug: customeros-outreach-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/customeros/openapi/customeros-outreach-api-openapi.yml
- filename: customeros-graph-ql-api-openapi.yml
  format: yaml
  label: CustomerOS Graph QL API
  slug: customeros-graph-ql-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/customeros/openapi/customeros-graph-ql-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: false
  domain: customeros.ai
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - facebook
  - google
  - microsoft
hosts:
- cert_expires: Feb  6 15:11:51 2027 GMT
  host: customeros.ai
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 30 06:19:55 2027 GMT
  host: docs.customeros.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- host: api.customeros.ai
  https: false
  https_record:
    present: false
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: CustomerOS Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for CustomerOS, probed live across 3 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: CustomerOS
provider_slug: customeros
slug: customeros-domain-security
source_filename: customeros-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: customeros.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  6 15:11:51 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.customeros.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 30 06:19:55 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.customeros.ai\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: customeros.ai\n  dnssec: true\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - facebook\n  - google\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/customeros/security/customeros-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- CRM
- Revenue
- Go-To-Market
- Lead Intelligence
- Visitor Identification
- Attribution
- Email Verification
- Data Enrichment
- GraphQL
- Open Source
- A2A
---
