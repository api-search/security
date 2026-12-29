---
api_specs:
- filename: pylota-io-agent-tools-api-openapi.yml
  format: yaml
  label: Slotlock Agent tools API
  slug: pylota-io-agent-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pylota-io/openapi/pylota-io-agent-tools-api-openapi.yml
- filename: pylota-io-application-api-openapi.yml
  format: yaml
  label: Slotlock Application API
  slug: pylota-io-application-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pylota-io/openapi/pylota-io-application-api-openapi.yml
- filename: pylota-io-partner-api-openapi.yml
  format: yaml
  label: Slotlock Partner API
  slug: pylota-io-partner-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pylota-io/openapi/pylota-io-partner-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-25'
    published: false
  dnssec: true
  dnssec_validated: false
  domain: pylota.io
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  8 01:11:24 2027 GMT
  host: slotlock.pylota.io
  hsts: true
  hsts_max_age: 15552000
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
- cert_expires: Feb 18 20:50:52 2027 GMT
  host: slotlock-api.pylota.io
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
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Slotlock Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Slotlock, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Slotlock
provider_slug: pylota-io
slug: pylota-io-domain-security
source_filename: pylota-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: slotlock.pylota.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  8 01:11:24 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\n- host: slotlock-api.pylota.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 18 20:50:52 2027 GMT\n  hsts: null\ndomains:\n- domain: pylota.io\n  dnssec: true\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-25'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/pylota-io/security/pylota-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Booking
- Scheduling
- Calendar
- AI Agents
- MCP
- A2A
- Open Source
---
