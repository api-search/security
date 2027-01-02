---
api_specs:
- filename: launchflag-dev-evaluation-api-openapi.yml
  format: yaml
  label: LaunchFlag Evaluation API
  slug: launchflag-dev-evaluation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/launchflag-dev/openapi/launchflag-dev-evaluation-api-openapi.yml
- filename: launchflag-dev-management-api-openapi.yml
  format: yaml
  label: LaunchFlag Management API
  slug: launchflag-dev-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/launchflag-dev/openapi/launchflag-dev-management-api-openapi.yml
- filename: launchflag-dev-meta-api-openapi.yml
  format: yaml
  label: LaunchFlag Meta API
  slug: launchflag-dev-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/launchflag-dev/openapi/launchflag-dev-meta-api-openapi.yml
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
  domain: launchflag.dev
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 31 17:32:12 2027 GMT
  host: launchflag.dev
  hsts: null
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
name: LaunchFlag Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for LaunchFlag, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: LaunchFlag
provider_slug: launchflag-dev
slug: launchflag-dev-domain-security
source_filename: launchflag-dev-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: launchflag.dev\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 31 17:32:12 2027 GMT\n  hsts: null\ndomains:\n- domain: launchflag.dev\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/launchflag-dev/security/launchflag-dev-domain-security.yml
summary_line: TLSv1.3
tags:
- Feature Flags
- Kill Switch
- Rollouts
- Targeting
- Audit Logs
- SDK
---
