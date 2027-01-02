---
api_specs:
- filename: capabilityhostprotocol-com-api-openapi.json
  format: json
  label: Capability Host Protocol — Public API API
  slug: capability-host-protocol-public-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/capabilityhostprotocol-com/openapi/_original/capabilityhostprotocol-com-api-openapi.json
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: capabilityhostprotocol.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  6 05:09:20 2027 GMT
  host: capabilityhostprotocol.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  6 03:43:05 2027 GMT
  host: www.capabilityhostprotocol.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Capability Host Protocol Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Capability Host Protocol, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC absent.'
provider_name: Capability Host Protocol
provider_slug: capabilityhostprotocol-com
slug: capabilityhostprotocol-com-domain-security
source_filename: capabilityhostprotocol-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: capabilityhostprotocol.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  6 05:09:20 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: www.capabilityhostprotocol.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  6 03:43:05 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: capabilityhostprotocol.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/capabilityhostprotocol-com/security/capabilityhostprotocol-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC
tags:
- Artificial Intelligence
- Governance
- Protocol
- Capabilities
- Agents
---
