---
api_specs:
- filename: trafficparrot-orders-api-openapi.yml
  format: yaml
  label: Traffic Parrot Orders API
  slug: trafficparrot-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trafficparrot/openapi/trafficparrot-orders-api-openapi.yml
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
  domain: trafficparrot.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
  - openai
hosts:
- cert_expires: Apr  7 23:59:59 2027 GMT
  host: trafficparrot.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Traffic Parrot Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Traffic Parrot, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=none).'
provider_name: Traffic Parrot
provider_slug: trafficparrot
slug: trafficparrot-domain-security
source_filename: trafficparrot-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: trafficparrot.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr  7 23:59:59 2027 GMT\n  hsts: false\ndomains:\n- domain: trafficparrot.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  - openai\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/trafficparrot/security/trafficparrot-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- API Simulation
- Development Tools
- AI Agents
- Testing
---
