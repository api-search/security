---
api_specs:
- filename: contractbook-attachments-api-openapi.yml
  format: yaml
  label: Contractbook Attachments API
  slug: contractbook-attachments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/contractbook/openapi/contractbook-attachments-api-openapi.yml
- filename: contractbook-automations-api-openapi.yml
  format: yaml
  label: Contractbook Automations API
  slug: contractbook-automations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/contractbook/openapi/contractbook-automations-api-openapi.yml
- filename: contractbook-document-sharing-api-openapi.yml
  format: yaml
  label: Contractbook Document sharing API
  slug: contractbook-document-sharing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/contractbook/openapi/contractbook-document-sharing-api-openapi.yml
- filename: contractbook-documents-api-openapi.yml
  format: yaml
  label: Contractbook Documents API
  slug: contractbook-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/contractbook/openapi/contractbook-documents-api-openapi.yml
- filename: contractbook-spaces-api-openapi.yml
  format: yaml
  label: Contractbook Spaces API
  slug: contractbook-spaces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/contractbook/openapi/contractbook-spaces-api-openapi.yml
- filename: contractbook-templates-api-openapi.yml
  format: yaml
  label: Contractbook Templates API
  slug: contractbook-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/contractbook/openapi/contractbook-templates-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: contractbook.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - facebook
  - google
  - hubspot
  - stripe
hosts:
- cert_expires: Feb  6 13:35:24 2027 GMT
  host: contractbook.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  6 13:35:24 2027 GMT
  host: api.contractbook.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 25 12:13:46 2027 GMT
  host: api-staging.contractbook.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Contractbook Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Contractbook, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Contractbook
provider_slug: contractbook
slug: contractbook-domain-security
source_filename: contractbook-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: contractbook.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  6 13:35:24 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.contractbook.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  6 13:35:24 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api-staging.contractbook.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 25 12:13:46 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: contractbook.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - facebook\n  - google\n  - hubspot\n  - stripe\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n\
  \  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/contractbook/security/contractbook-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Contract Management
- Contract Lifecycle Management
- Legal
- E-Signature
- Contracts
- Document Automation
- Legal Tech
---
