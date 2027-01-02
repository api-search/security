---
api_specs:
- filename: agentdomainsearch-com-api-openapi.json
  format: json
  label: Agent Domain Search Api API
  slug: agent-domain-search-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentdomainsearch-com/openapi/_original/agentdomainsearch-com-api-openapi.json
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
  domain: agentdomainsearch.com
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Mar  5 10:35:11 2027 GMT
  host: agentdomainsearch.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Agent Domain Search Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Agent Domain Search, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: Agent Domain Search
provider_slug: agentdomainsearch-com
slug: agentdomainsearch-com-domain-security
source_filename: agentdomainsearch-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: agentdomainsearch.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  5 10:35:11 2027 GMT\n  hsts: false\ndomains:\n- domain: agentdomainsearch.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/agentdomainsearch-com/security/agentdomainsearch-com-domain-security.yml
summary_line: TLSv1.3
tags:
- Domain Registration
- DNS Management
---
