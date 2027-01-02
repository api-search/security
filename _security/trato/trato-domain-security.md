---
api_specs:
- filename: trato-contracts-api-openapi.yml
  format: yaml
  label: Trato Contracts API
  slug: trato-contracts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trato/openapi/trato-contracts-api-openapi.yml
- filename: trato-custom-properties-api-openapi.yml
  format: yaml
  label: Trato Custom Properties API
  slug: trato-custom-properties-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trato/openapi/trato-custom-properties-api-openapi.yml
- filename: trato-participants-api-openapi.yml
  format: yaml
  label: Trato Participants API
  slug: trato-participants-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trato/openapi/trato-participants-api-openapi.yml
- filename: trato-spectators-api-openapi.yml
  format: yaml
  label: Trato Spectators API
  slug: trato-spectators-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trato/openapi/trato-spectators-api-openapi.yml
- filename: trato-templates-api-openapi.yml
  format: yaml
  label: Trato Templates API
  slug: trato-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trato/openapi/trato-templates-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: trato.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - ahrefs
  - anthropic
  - google
hosts:
- cert_expires: Mar 28 23:59:59 2027 GMT
  host: trato.io
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jun 24 06:29:33 2027 GMT
  host: developer.trato.io
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 21 23:59:59 2027 GMT
  host: enterprise.api.trato.io
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Trato Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Trato, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Trato
provider_slug: trato
slug: trato-domain-security
source_filename: trato-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: trato.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 28 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: developer.trato.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 24 06:29:33 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: enterprise.api.trato.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 21 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: trato.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - ahrefs\n  - anthropic\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published:\
  \ false\n"
source_yaml_url: https://artifacts.apis.io/trato/security/trato-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Contract Management
- Contract Lifecycle Management
- E-Signature
- Legal Tech
- Document Management
- Workflow Automation
- Legal
---
