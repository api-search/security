---
api_specs:
- filename: tempus-ex-fusionfeed-asyncapi.yml
  format: yaml
  label: FusionFeed
  slug: fusionfeed
  spec_type: AsyncAPI
  url: https://artifacts.apis.io/tempus-ex/asyncapi/tempus-ex-fusionfeed-asyncapi.yml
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
  domain: tempus-ex.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - apple
  - atlassian
  - google
  - microsoft
  - slack
hosts:
- cert_expires: Jun 10 06:07:51 2027 GMT
  host: tempus-ex.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  5 23:59:59 2027 GMT
  host: docs.tempus-ex.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 22 02:39:48 2027 GMT
  host: feed.fusion.tempus-ex.com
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
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Tempus Ex Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Tempus Ex, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Tempus Ex
provider_slug: tempus-ex
slug: tempus-ex-domain-security
source_filename: tempus-ex-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: tempus-ex.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 10 06:07:51 2027 GMT\n  hsts: false\n- host: docs.tempus-ex.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  5 23:59:59 2027 GMT\n  hsts: false\n- host: feed.fusion.tempus-ex.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 22 02:39:48 2027 GMT\n  hsts: false\ndomains:\n- domain: tempus-ex.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - apple\n  - atlassian\n  - google\n  - microsoft\n  - slack\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n\
  \  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/tempus-ex/security/tempus-ex-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Sports Data
- Sports
- Video
- Streaming
- Telemetry
- GraphQL
- REST
- Media
- NFL
- Analytics
- Real-Time
---
