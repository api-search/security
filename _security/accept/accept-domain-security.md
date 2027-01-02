---
api_specs:
- filename: accept-agents-api-openapi.yml
  format: yaml
  label: Accept Agents API
  slug: accept-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/accept/openapi/accept-agents-api-openapi.yml
- filename: accept-aisystems-api-openapi.yml
  format: yaml
  label: Accept Aisystems API
  slug: accept-aisystems-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/accept/openapi/accept-aisystems-api-openapi.yml
- filename: accept-capabilities-api-openapi.yml
  format: yaml
  label: Accept Capabilities API
  slug: accept-capabilities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/accept/openapi/accept-capabilities-api-openapi.yml
- filename: accept-coverage-api-openapi.yml
  format: yaml
  label: Accept Coverage API
  slug: accept-coverage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/accept/openapi/accept-coverage-api-openapi.yml
- filename: accept-decisions-api-openapi.yml
  format: yaml
  label: Accept Decisions API
  slug: accept-decisions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/accept/openapi/accept-decisions-api-openapi.yml
- filename: accept-drift-api-openapi.yml
  format: yaml
  label: Accept Drift API
  slug: accept-drift-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/accept/openapi/accept-drift-api-openapi.yml
- filename: accept-envelopes-api-openapi.yml
  format: yaml
  label: Accept Envelopes API
  slug: accept-envelopes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/accept/openapi/accept-envelopes-api-openapi.yml
- filename: accept-escalation-targets-api-openapi.yml
  format: yaml
  label: Accept Escalation Targets API
  slug: accept-escalation-targets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/accept/openapi/accept-escalation-targets-api-openapi.yml
- filename: accept-escalations-api-openapi.yml
  format: yaml
  label: Accept Escalations API
  slug: accept-escalations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/accept/openapi/accept-escalations-api-openapi.yml
- filename: accept-evaluate-api-openapi.yml
  format: yaml
  label: Accept Evaluate API
  slug: accept-evaluate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/accept/openapi/accept-evaluate-api-openapi.yml
- filename: accept-evidence-api-openapi.yml
  format: yaml
  label: Accept Evidence API
  slug: accept-evidence-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/accept/openapi/accept-evidence-api-openapi.yml
- filename: accept-fail-mode-policies-api-openapi.yml
  format: yaml
  label: Accept Fail Mode Policies API
  slug: accept-fail-mode-policies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/accept/openapi/accept-fail-mode-policies-api-openapi.yml
- filename: accept-grants-api-openapi.yml
  format: yaml
  label: Accept Grants API
  slug: accept-grants-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/accept/openapi/accept-grants-api-openapi.yml
- filename: accept-graphs-api-openapi.yml
  format: yaml
  label: Accept Graphs API
  slug: accept-graphs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/accept/openapi/accept-graphs-api-openapi.yml
- filename: accept-healthz-api-openapi.yml
  format: yaml
  label: Accept Healthz API
  slug: accept-healthz-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/accept/openapi/accept-healthz-api-openapi.yml
- filename: accept-platform-api-openapi.yml
  format: yaml
  label: Accept Platform API
  slug: accept-platform-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/accept/openapi/accept-platform-api-openapi.yml
- filename: accept-processes-api-openapi.yml
  format: yaml
  label: Accept Processes API
  slug: accept-processes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/accept/openapi/accept-processes-api-openapi.yml
- filename: accept-profiles-api-openapi.yml
  format: yaml
  label: Accept Profiles API
  slug: accept-profiles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/accept/openapi/accept-profiles-api-openapi.yml
- filename: accept-readyz-api-openapi.yml
  format: yaml
  label: Accept Readyz API
  slug: accept-readyz-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/accept/openapi/accept-readyz-api-openapi.yml
- filename: accept-reviews-api-openapi.yml
  format: yaml
  label: Accept Reviews API
  slug: accept-reviews-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/accept/openapi/accept-reviews-api-openapi.yml
- filename: accept-surfaces-api-openapi.yml
  format: yaml
  label: Accept Surfaces API
  slug: accept-surfaces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/accept/openapi/accept-surfaces-api-openapi.yml
- filename: accept-business-services-api-openapi.yml
  format: yaml
  label: Accept Business Services API
  slug: accept-business-services-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/accept/openapi/accept-business-services-api-openapi.yml
- filename: accept-control-plane-api-openapi.yml
  format: yaml
  label: Accept Control Plane API
  slug: accept-control-plane-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/accept/openapi/accept-control-plane-api-openapi.yml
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
  domain: accept.io
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications: []
hosts:
- host: www.accept.io
  https: false
  https_record:
    alpn:
    - h3
    - h2
    ech: false
    present: true
    priority: 1
    target: .
- cert_expires: May 19 23:59:59 2027 GMT
  host: midas.accept.io
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Accept Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Accept, probed live across 2 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Accept
provider_slug: accept
slug: accept-domain-security
source_filename: accept-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.accept.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: false\n- host: midas.accept.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 19 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: accept.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications: []\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/accept/security/accept-domain-security.yml
summary_line: TLSv1.3
tags:
- Company
- Enterprise
- Governance
- AI Agents
- Authority
- Decision Governance
- Audit
- Open Source
- Real-Time
---
