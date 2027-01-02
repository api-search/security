---
api_specs:
- filename: portnox-openapi-generated.yml
  format: yaml
  label: Portnox API
  slug: portnox-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/portnox/openapi/_ae-authored/portnox-openapi-generated.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-19'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: portnox.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - atlassian
  - docusign
  - google
hosts:
- cert_expires: Feb 12 01:53:33 2027 GMT
  host: www.portnox.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Portnox Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Portnox, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Portnox
provider_slug: portnox
slug: portnox-domain-security
source_filename: portnox-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-19'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.portnox.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 12 01:53:33 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: portnox.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - docusign\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-19'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/portnox/security/portnox-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Network Security
- Zero Trust
- NAC
- ZTNA
- Cloud
---
