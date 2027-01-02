---
api_specs:
- filename: channels-dvr-apps-openapi-generated.yml
  format: yaml
  label: Channels DVR apps API
  slug: apps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/channels-dvr/openapi/_ae-authored/channels-dvr-apps-openapi-generated.yml
- filename: channels-dvr-server-openapi-generated.yml
  format: yaml
  label: Channels DVR server API
  slug: server-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/channels-dvr/openapi/_ae-authored/channels-dvr-server-openapi-generated.yml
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
  domain: getchannels.com
  mta_sts: false
  mx: 6
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 25 14:01:27 2027 GMT
  host: getchannels.com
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
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Channels DVR Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Channels DVR, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Channels DVR
provider_slug: channels-dvr
slug: channels-dvr-domain-security
source_filename: channels-dvr-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: getchannels.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 25 14:01:27 2027 GMT\n  hsts: false\ndomains:\n- domain: getchannels.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications: []\n  mx: 6\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/channels-dvr/security/channels-dvr-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Streaming
- DVR
- TV
- Automation
---
