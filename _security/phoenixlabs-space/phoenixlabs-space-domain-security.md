---
api_specs:
- filename: phoenixlabs-space-agents-api-openapi.yml
  format: yaml
  label: Phoenix Labs Agents API
  slug: phoenixlabs-space-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phoenixlabs-space/openapi/phoenixlabs-space-agents-api-openapi.yml
- filename: phoenixlabs-space-balance-api-openapi.yml
  format: yaml
  label: Phoenix Labs Balance API
  slug: phoenixlabs-space-balance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phoenixlabs-space/openapi/phoenixlabs-space-balance-api-openapi.yml
- filename: phoenixlabs-space-cloud-restore-api-openapi.yml
  format: yaml
  label: Phoenix Labs Cloud Restore API
  slug: phoenixlabs-space-cloud-restore-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phoenixlabs-space/openapi/phoenixlabs-space-cloud-restore-api-openapi.yml
- filename: phoenixlabs-space-connect-api-openapi.yml
  format: yaml
  label: Phoenix Labs Connect API
  slug: phoenixlabs-space-connect-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phoenixlabs-space/openapi/phoenixlabs-space-connect-api-openapi.yml
- filename: phoenixlabs-space-motion-api-openapi.yml
  format: yaml
  label: Phoenix Labs Motion API
  slug: phoenixlabs-space-motion-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phoenixlabs-space/openapi/phoenixlabs-space-motion-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: phoenixlabs.space
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 24 07:46:37 2027 GMT
  host: phoenixlabs.space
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
- cert_expires: Mar  2 18:52:51 2027 GMT
  host: api.phoenixlabs.space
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
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Phoenix Labs Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Phoenix Labs, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Phoenix Labs
provider_slug: phoenixlabs-space
slug: phoenixlabs-space-domain-security
source_filename: phoenixlabs-space-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: phoenixlabs.space\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 24 07:46:37 2027 GMT\n  hsts: false\n- host: api.phoenixlabs.space\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  2 18:52:51 2027 GMT\n  hsts: false\ndomains:\n- domain: phoenixlabs.space\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/phoenixlabs-space/security/phoenixlabs-space-domain-security.yml
summary_line: TLSv1.3
tags:
- Video Restoration
- Video Upscaling
- Private AI Chat
---
