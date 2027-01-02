---
api_specs:
- filename: dxc-technology-integration-api-openapi.yml
  format: yaml
  label: DXC Technology Integration API
  slug: dxc-technology-integration-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dxc-technology/openapi/dxc-technology-integration-api-openapi.yml
- filename: dxc-technology-platform-api-openapi.yml
  format: yaml
  label: DXC Technology Platform API
  slug: dxc-technology-platform-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dxc-technology/openapi/dxc-technology-platform-api-openapi.yml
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
  domain: dxc.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: none
  tls_rpt: false
  txt_verifications:
  - adobe
  - ahrefs
  - amazon-ses
  - anthropic
  - apple
  - atlassian
  - cisco
  - docusign
  - facebook
  - google
  - microsoft
hosts:
- cert_expires: Mar 11 23:59:59 2027 GMT
  host: dxc.com
  hsts: true
  hsts_max_age: 31557600
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- host: developer.dxc.com
  https: false
  https_record:
    present: false
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: DXC Technology Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for DXC Technology, probed live across 2 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: DXC Technology
provider_slug: dxc-technology
slug: dxc-technology-domain-security
source_filename: dxc-technology-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: dxc.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 11 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31557600\n- host: developer.dxc.com\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: dxc.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: none\n  txt_verifications:\n  - adobe\n  - ahrefs\n  - amazon-ses\n  - anthropic\n  - apple\n  - atlassian\n  - cisco\n  - docusign\n  - facebook\n  - google\n  - microsoft\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/dxc-technology/security/dxc-technology-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- IT Services
- Enterprise
- Platform
- Integration
---
