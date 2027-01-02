---
api_specs:
- filename: takedowncoop-getingeniousai-com-openapi.yml
  format: yaml
  label: TakedownCoop API
  slug: takedowncoop-getingeniousai-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/takedowncoop-getingeniousai-com/openapi/takedowncoop-getingeniousai-com-openapi.yml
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
  domain: getingeniousai.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ?all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 19 21:56:34 2027 GMT
  host: takedowncoop.getingeniousai.com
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
name: TakedownCoop (Ingenious AI) Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for TakedownCoop (Ingenious AI), probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: TakedownCoop (Ingenious AI)
provider_slug: takedowncoop-getingeniousai-com
slug: takedowncoop-getingeniousai-com-domain-security
source_filename: takedowncoop-getingeniousai-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: takedowncoop.getingeniousai.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 19 21:56:34 2027 GMT\n  hsts: null\ndomains:\n- domain: getingeniousai.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ?all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/takedowncoop-getingeniousai-com/security/takedowncoop-getingeniousai-com-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Brand Protection
- Takedown Packets
- Small Business
- DNS Monitoring
- Certificate Transparency
---
