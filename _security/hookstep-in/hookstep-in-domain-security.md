---
api_specs:
- filename: hookstep-in-applications-api-openapi.yml
  format: yaml
  label: Hookpost Applications API
  slug: hookstep-in-applications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hookstep-in/openapi/hookstep-in-applications-api-openapi.yml
- filename: hookstep-in-company-api-openapi.yml
  format: yaml
  label: Hookpost Company API
  slug: hookstep-in-company-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hookstep-in/openapi/hookstep-in-company-api-openapi.yml
- filename: hookstep-in-jobs-api-openapi.yml
  format: yaml
  label: Hookpost Jobs API
  slug: hookstep-in-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hookstep-in/openapi/hookstep-in-jobs-api-openapi.yml
- filename: hookstep-in-profile-api-openapi.yml
  format: yaml
  label: Hookpost Profile API
  slug: hookstep-in-profile-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hookstep-in/openapi/hookstep-in-profile-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-29'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: hookstep.in
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - facebook
  - google
hosts:
- cert_expires: Jan 30 08:36:38 2027 GMT
  host: hookstep.in
  hsts: true
  hsts_max_age: 31536000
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
name: Hookpost Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Hookpost, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Hookpost
provider_slug: hookstep-in
slug: hookstep-in-domain-security
source_filename: hookstep-in-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-29'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: hookstep.in\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 30 08:36:38 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: hookstep.in\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - facebook\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-29'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/hookstep-in/security/hookstep-in-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- AI
- Hiring
- RemoteWork
- SoftwareEngineering
---
