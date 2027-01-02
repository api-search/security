---
api_specs:
- filename: agent4-io-api-openapi.json
  format: json
  label: chatagent-platform Api API
  slug: chatagent-platform-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agent4-io/openapi/_original/agent4-io-api-openapi.json
description: ''
domains:
- bimi: false
  caa:
  - dev.agent4.io.
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: agent4.io
  mta_sts: false
  mx: 1
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 12 14:04:53 2027 GMT
  host: agent4.io
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 12 05:24:53 2027 GMT
  host: api.agent4.io
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Agent4.io Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Agent4.io, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF absent, DMARC present (p=none).'
provider_name: Agent4.io
provider_slug: agent4-io
slug: agent4-io-domain-security
source_filename: agent4-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: agent4.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 12 14:04:53 2027 GMT\n  hsts: false\n- host: api.agent4.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 12 05:24:53 2027 GMT\n  hsts: null\ndomains:\n- domain: agent4.io\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - dev.agent4.io.\n  spf: false\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/agent4-io/security/agent4-io-domain-security.yml
summary_line: TLSv1.3 · DNSSEC · DMARC
tags:
- Artificial Intelligence
- Automation
- Customer Engagement
- Software-as-a-Service
- Agent Platform
---
