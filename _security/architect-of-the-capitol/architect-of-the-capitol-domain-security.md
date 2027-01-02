---
api_specs:
- filename: architect-of-the-capitol-accessibility-api-openapi.yml
  format: yaml
  label: Architect of the Capitol Accessibility API
  slug: architect-of-the-capitol-accessibility-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/architect-of-the-capitol/openapi/architect-of-the-capitol-accessibility-api-openapi.yml
- filename: architect-of-the-capitol-art-collection-api-openapi.yml
  format: yaml
  label: Architect of the Capitol Art Collection API
  slug: architect-of-the-capitol-art-collection-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/architect-of-the-capitol/openapi/architect-of-the-capitol-art-collection-api-openapi.yml
- filename: architect-of-the-capitol-buildings-api-openapi.yml
  format: yaml
  label: Architect of the Capitol Buildings API
  slug: architect-of-the-capitol-buildings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/architect-of-the-capitol/openapi/architect-of-the-capitol-buildings-api-openapi.yml
- filename: architect-of-the-capitol-preservation-api-openapi.yml
  format: yaml
  label: Architect of the Capitol Preservation API
  slug: architect-of-the-capitol-preservation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/architect-of-the-capitol/openapi/architect-of-the-capitol-preservation-api-openapi.yml
- filename: architect-of-the-capitol-visitor-information-api-openapi.yml
  format: yaml
  label: Architect of the Capitol Visitor Information API
  slug: architect-of-the-capitol-visitor-information-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/architect-of-the-capitol/openapi/architect-of-the-capitol-visitor-information-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: aoc.gov
  mta_sts: false
  mx: 6
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - adobe
  - apple
  - cisco
  - microsoft
hosts:
- cert_expires: Apr  9 23:59:59 2027 GMT
  host: www.aoc.gov
  hsts: false
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- host: api.aoc.gov
  https: false
  https_record:
    present: false
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Architect of the Capitol Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Architect of the Capitol, probed live across 2 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: Architect of the Capitol
provider_slug: architect-of-the-capitol
slug: architect-of-the-capitol-domain-security
source_filename: architect-of-the-capitol-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.aoc.gov\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr  9 23:59:59 2027 GMT\n  hsts: false\n- host: api.aoc.gov\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: aoc.gov\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - adobe\n  - apple\n  - cisco\n  - microsoft\n  mx: 6\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/architect-of-the-capitol/security/architect-of-the-capitol-domain-security.yml
summary_line: TLSv1.3 · DNSSEC · DMARC
tags:
- Federal Government
- Capitol Hill
- Congress
- Historic Preservation
- Government Services
---
