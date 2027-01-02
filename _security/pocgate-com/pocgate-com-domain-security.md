---
api_specs:
- filename: pocgate-com-openapi-generated.yml
  format: yaml
  label: PoCGate — GitHub Security Advisory & Bug Bounty Slop Filter API
  slug: pocgate-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pocgate-com/openapi/_ae-authored/pocgate-com-openapi-generated.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-30'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: pocgate.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Mar 11 15:41:22 2027 GMT
  host: pocgate.com
  hsts: null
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
name: PoCGate — GitHub Security Advisory & Bug Bounty Slop Filter Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for PoCGate — GitHub Security Advisory & Bug Bounty Slop Filter, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=none).'
provider_name: PoCGate — GitHub Security Advisory & Bug Bounty Slop Filter
provider_slug: pocgate-com
slug: pocgate-com-domain-security
source_filename: pocgate-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-30'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: pocgate.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 11 15:41:22 2027 GMT\n  hsts: null\ndomains:\n- domain: pocgate.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-30'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/pocgate-com/security/pocgate-com-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Security
- Bug Bounty
- Email Triage
- GitHub Advisories
- SaaS Security
---
