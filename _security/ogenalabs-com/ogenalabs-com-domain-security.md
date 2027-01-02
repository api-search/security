---
api_specs:
- filename: ogenalabs-com-token-risk-api-openapi.yml
  format: yaml
  label: ogenalabs-com Token Risk API
  slug: ogenalabs-com-token-risk-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ogenalabs-com/openapi/ogenalabs-com-token-risk-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  domain: ogenalabs.com
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: workers.dev
  mta_sts: false
  mx: 0
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications: []
hosts:
- host: ogenalabs.com
  https: false
  https_record:
    present: false
- host: api.ogenalabs.com
  https: false
  https_record:
    present: false
- cert_expires: Feb 22 02:46:12 2027 GMT
  host: token-risk-x402.parseen.workers.dev
  hsts: false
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
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: ogenalabs-com Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for ogenalabs-com, probed live across 3 host(s) and 2 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: ogenalabs-com
provider_slug: ogenalabs-com
slug: ogenalabs-com-domain-security
source_filename: ogenalabs-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: ogenalabs.com\n  https_record:\n    present: false\n  https: false\n- host: api.ogenalabs.com\n  https_record:\n    present: false\n  https: false\n- host: token-risk-x402.parseen.workers.dev\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 22 02:46:12 2027 GMT\n  hsts: false\ndomains:\n- domain: ogenalabs.com\n  dnssec: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: workers.dev\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n\
  \  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/ogenalabs-com/security/ogenalabs-com-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Artificial Intelligence
- Automation
- Blockchain
- Security
- Platform
---
