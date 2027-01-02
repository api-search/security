---
api_specs:
- filename: templated-renders-api-openapi.yml
  format: yaml
  label: Templated Renders API
  slug: templated-renders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/templated/openapi/templated-renders-api-openapi.yml
- filename: templated-templates-api-openapi.yml
  format: yaml
  label: Templated Templates API
  slug: templated-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/templated/openapi/templated-templates-api-openapi.yml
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
  domain: templated.io
  mta_sts: false
  mx: 6
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - openai
  - postman
hosts:
- cert_expires: Apr 18 23:59:59 2027 GMT
  host: templated.io
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Apr 18 23:59:59 2027 GMT
  host: api.templated.io
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Templated Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Templated, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Templated
provider_slug: templated
slug: templated-domain-security
source_filename: templated-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: templated.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 18 23:59:59 2027 GMT\n  hsts: false\n- host: api.templated.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 18 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: templated.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - openai\n  - postman\n  mx: 6\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/templated/security/templated-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Image Generation
- PDF Generation
- Templates
- Rendering
- Automation
---
