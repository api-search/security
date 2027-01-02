---
api_specs:
- filename: styra-batch-api-openapi.yml
  format: yaml
  label: Styra Batch API
  slug: styra-batch-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/styra/openapi/styra-batch-api-openapi.yml
- filename: styra-compile-api-openapi.yml
  format: yaml
  label: Styra Compile API
  slug: styra-compile-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/styra/openapi/styra-compile-api-openapi.yml
- filename: styra-data-api-openapi.yml
  format: yaml
  label: Styra Data API
  slug: styra-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/styra/openapi/styra-data-api-openapi.yml
- filename: styra-enterprise-opa-rest-api-api-openapi.yml
  format: yaml
  label: Styra Enterprise OPA REST API
  slug: styra-enterprise-opa-rest-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/styra/openapi/styra-enterprise-opa-rest-api-api-openapi.yml
- filename: styra-health-api-openapi.yml
  format: yaml
  label: Styra Health API
  slug: styra-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/styra/openapi/styra-health-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - ;; connection timed out; no servers could be reached
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: openpolicyagent.org
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Jan 16 17:37:42 2027 GMT
  host: www.openpolicyagent.org
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Styra Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Styra, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: Styra
provider_slug: styra
slug: styra-domain-security
source_filename: styra-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.openpolicyagent.org\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 16 17:37:42 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: openpolicyagent.org\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - ;; connection timed out; no servers could be reached\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/styra/security/styra-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Company
- Cybersecurity
- Authorization
- Policy as Code
- OPA
- Access Control
- Cloud-Native
- API Security
---
