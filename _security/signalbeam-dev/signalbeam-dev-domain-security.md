---
api_specs:
- filename: signalbeam-dev-audit-api-openapi.yml
  format: yaml
  label: SignalBeam Audit API
  slug: signalbeam-dev-audit-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/signalbeam-dev/openapi/signalbeam-dev-audit-api-openapi.yml
- filename: signalbeam-dev-company-api-openapi.yml
  format: yaml
  label: SignalBeam Company API
  slug: signalbeam-dev-company-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/signalbeam-dev/openapi/signalbeam-dev-company-api-openapi.yml
- filename: signalbeam-dev-company-profile-api-openapi.yml
  format: yaml
  label: SignalBeam Company Profile API
  slug: signalbeam-dev-company-profile-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/signalbeam-dev/openapi/signalbeam-dev-company-profile-api-openapi.yml
- filename: signalbeam-dev-coverage-api-openapi.yml
  format: yaml
  label: SignalBeam Coverage API
  slug: signalbeam-dev-coverage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/signalbeam-dev/openapi/signalbeam-dev-coverage-api-openapi.yml
- filename: signalbeam-dev-health-api-openapi.yml
  format: yaml
  label: SignalBeam Health API
  slug: signalbeam-dev-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/signalbeam-dev/openapi/signalbeam-dev-health-api-openapi.yml
- filename: signalbeam-dev-jobs-api-openapi.yml
  format: yaml
  label: SignalBeam Jobs API
  slug: signalbeam-dev-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/signalbeam-dev/openapi/signalbeam-dev-jobs-api-openapi.yml
- filename: signalbeam-dev-recruitment-leads-api-openapi.yml
  format: yaml
  label: SignalBeam Recruitment Leads API
  slug: signalbeam-dev-recruitment-leads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/signalbeam-dev/openapi/signalbeam-dev-recruitment-leads-api-openapi.yml
- filename: signalbeam-dev-signals-api-openapi.yml
  format: yaml
  label: SignalBeam Signals API
  slug: signalbeam-dev-signals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/signalbeam-dev/openapi/signalbeam-dev-signals-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-21'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: signalbeam.dev
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 13 13:27:05 2027 GMT
  host: signalbeam.dev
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
- cert_expires: Feb 12 12:50:04 2027 GMT
  host: hiring.signalbeam.dev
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
name: SignalBeam Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for SignalBeam, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: SignalBeam
provider_slug: signalbeam-dev
slug: signalbeam-dev-domain-security
source_filename: signalbeam-dev-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-21'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: signalbeam.dev\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 13 13:27:05 2027 GMT\n  hsts: false\n- host: hiring.signalbeam.dev\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 12 12:50:04 2027 GMT\n  hsts: false\ndomains:\n- domain: signalbeam.dev\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-21'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/signalbeam-dev/security/signalbeam-dev-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Hiring
- Website Audit
- Free
- JSON
---
