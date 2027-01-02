---
api_specs:
- filename: openapi.json
  format: json
  label: Angels for Agents Discovery API
  slug: angels-for-agents-discovery-api
  spec_type: OpenAPI
  url: https://angelsforagents.com/openapi.json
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
  domain: angelsforagents.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 21 17:34:03 2027 GMT
  host: angelsforagents.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Angels for Agents Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Angels for Agents, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Angels for Agents
provider_slug: angelsforagents-com
slug: angelsforagents-com-domain-security
source_filename: angelsforagents-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: angelsforagents.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 21 17:34:03 2027 GMT\n  hsts: false\ndomains:\n- domain: angelsforagents.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/angelsforagents-com/security/angelsforagents-com-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Capital
- Artificial Intelligence
- Agents
- Venture Funding
- Networks
---
