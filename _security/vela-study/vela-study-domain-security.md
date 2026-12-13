---
api_specs:
- filename: vela-study-openapi.yml
  format: yaml
  label: Vela API
  slug: vela-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vela-study/openapi/vela-study-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-27'
    published: false
  dnssec: false
  domain: vela.study
  spf: false
hosts:
- cert_expires: Jan 14 11:22:09 2027 GMT
  host: vela.study
  hsts: null
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Vela Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Vela, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=none).'
provider_name: Vela
provider_slug: vela-study
slug: vela-study-domain-security
source_filename: vela-study-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-27'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: vela.study\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 14 11:22:09 2027 GMT\n  hsts: null\ndomains:\n- domain: vela.study\n  dnssec: false\n  caa: []\n  spf: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-27'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/vela-study/security/vela-study-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Artificial Intelligence
- Art
- Literature
- Emotion
- Behavioral Science
---
