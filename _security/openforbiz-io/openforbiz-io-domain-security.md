---
api_specs:
- filename: openforbiz-io-handoff-api-openapi.yml
  format: yaml
  label: OFB — OpenForBiz Handoff Handoff API
  slug: openforbiz-io-handoff-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openforbiz-io/openapi/openforbiz-io-handoff-api-openapi.yml
- filename: openforbiz-io-runner-interest-api-openapi.yml
  format: yaml
  label: OFB — OpenForBiz Handoff Runner Interest API
  slug: openforbiz-io-runner-interest-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openforbiz-io/openapi/openforbiz-io-runner-interest-api-openapi.yml
- filename: openforbiz-io-runners-api-openapi.yml
  format: yaml
  label: OFB — OpenForBiz Handoff Runners API
  slug: openforbiz-io-runners-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openforbiz-io/openapi/openforbiz-io-runners-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-25'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: openforbiz.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 19 00:51:40 2027 GMT
  host: openforbiz.io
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
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: OFB — OpenForBiz Handoff Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for OFB — OpenForBiz Handoff, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: OFB — OpenForBiz Handoff
provider_slug: openforbiz-io
slug: openforbiz-io-domain-security
source_filename: openforbiz-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: openforbiz.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 19 00:51:40 2027 GMT\n  hsts: false\ndomains:\n- domain: openforbiz.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-25'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/openforbiz-io/security/openforbiz-io-domain-security.yml
summary_line: TLSv1.3
tags:
- Company
- AI Agents
- MCP
- Human Handoff
- Gig Economy
- Errands
- Sandbox
- Canada
---
