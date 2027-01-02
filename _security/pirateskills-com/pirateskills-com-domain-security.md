---
api_specs:
- filename: pirateskills-com-discovery-api-openapi.yml
  format: yaml
  label: Pirate Skills Discovery API
  slug: pirateskills-com-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pirateskills-com/openapi/pirateskills-com-discovery-api-openapi.yml
- filename: pirateskills-com-public-tools-api-openapi.yml
  format: yaml
  label: Pirate Skills Public tools API
  slug: pirateskills-com-public-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pirateskills-com/openapi/pirateskills-com-public-tools-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    agents: []
    checked: '2026-12-17'
    index:
    - alpn:
      - h2
      target: pirateskills.com
    published: true
  dnssec: true
  dnssec_validated: false
  domain: pirateskills.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - facebook
  - google
  - microsoft
  - openai
  - stripe
hosts:
- cert_expires: Mar 11 15:47:43 2027 GMT
  host: pirateskills.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Pirate Skills Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Pirate Skills, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: Pirate Skills
provider_slug: pirateskills-com
slug: pirateskills-com-domain-security
source_filename: pirateskills-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: pirateskills.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 11 15:47:43 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: pirateskills.com\n  dnssec: true\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - facebook\n  - google\n  - microsoft\n  - openai\n  - stripe\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: true\n    index:\n    - target: pirateskills.com\n      alpn:\n      - h2\n    agents: []\n"
source_yaml_url: https://artifacts.apis.io/pirateskills-com/security/pirateskills-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Growth Marketing
- Startups
- Community
- Education
- Germany
---
