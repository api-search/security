---
api_specs:
- filename: trustline-app-account-api-openapi.yml
  format: yaml
  label: Trustline Account API
  slug: trustline-app-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trustline-app/openapi/trustline-app-account-api-openapi.yml
- filename: trustline-app-documents-api-openapi.yml
  format: yaml
  label: Trustline Documents API
  slug: trustline-app-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trustline-app/openapi/trustline-app-documents-api-openapi.yml
- filename: trustline-app-ops-api-openapi.yml
  format: yaml
  label: Trustline Ops API
  slug: trustline-app-ops-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trustline-app/openapi/trustline-app-ops-api-openapi.yml
- filename: trustline-app-sign-up-api-openapi.yml
  format: yaml
  label: Trustline Sign Up API
  slug: trustline-app-sign-up-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trustline-app/openapi/trustline-app-sign-up-api-openapi.yml
- filename: trustline-app-templates-api-openapi.yml
  format: yaml
  label: Trustline Templates API
  slug: trustline-app-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trustline-app/openapi/trustline-app-templates-api-openapi.yml
- filename: trustline-app-webhooks-api-openapi.yml
  format: yaml
  label: Trustline Webhooks API
  slug: trustline-app-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trustline-app/openapi/trustline-app-webhooks-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  - 0 issue "sectigo.com"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: trustline.app
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Jan 24 20:05:53 2027 GMT
  host: trustline.app
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Trustline Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Trustline, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Trustline
provider_slug: trustline-app
slug: trustline-app-domain-security
source_filename: trustline-app-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: trustline.app\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 24 20:05:53 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: trustline.app\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  - 0 issue \"sectigo.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/trustline-app/security/trustline-app-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- E-Signature
- AI Agents
- MCP
- REST API
- Digital Contracts
---
