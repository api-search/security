---
api_specs:
- filename: daypilot-org-discovery-api-openapi.yml
  format: yaml
  label: DayPilot Discovery API
  slug: daypilot-org-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/daypilot-org/openapi/daypilot-org-discovery-api-openapi.yml
- filename: daypilot-org-generation-api-openapi.yml
  format: yaml
  label: DayPilot Generation API
  slug: daypilot-org-generation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/daypilot-org/openapi/daypilot-org-generation-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: daypilot.org
  mta_sts: false
  mx: 7
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 10 14:48:07 2027 GMT
  host: daypilot.org
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 20 10:22:59 2027 GMT
  host: builder.daypilot.org
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: DayPilot Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for DayPilot, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: DayPilot
provider_slug: daypilot-org
slug: daypilot-org-domain-security
source_filename: daypilot-org-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: daypilot.org\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 10 14:48:07 2027 GMT\n  hsts: false\n- host: builder.daypilot.org\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 20 10:22:59 2027 GMT\n  hsts: false\ndomains:\n- domain: daypilot.org\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 7\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/daypilot-org/security/daypilot-org-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Calendar
- Scheduler
- Gantt Chart
- UI Components
- Open Source
---
