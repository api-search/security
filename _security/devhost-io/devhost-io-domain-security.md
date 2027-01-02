---
api_specs:
- filename: devhost-io-openapi-generated.yml
  format: yaml
  label: Devhost DNS API
  slug: devhost-dns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/devhost-io/openapi/_ae-authored/devhost-io-openapi-generated.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issuewild "digicert.com; cansignhttpexchanges=yes"
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "pki.goog; cansignhttpexchanges=yes"
  - 0 issuewild "ssl.com"
  - 0 iodef "mailto:support@devhost.io"
  - 0 issue "comodoca.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    agents: []
    checked: '2026-12-24'
    index:
    - alpn:
      - h2
      target: devhost.io
    published: true
  dnssec: true
  dnssec_validated: true
  domain: devhost.io
  mta_sts: true
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: true
  txt_verifications: []
hosts:
- cert_expires: Feb 23 06:27:46 2027 GMT
  host: devhost.io
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Devhost.io Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Devhost.io, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Devhost.io
provider_slug: devhost-io
slug: devhost-io-domain-security
source_filename: devhost-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: devhost.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 23 06:27:46 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: devhost.io\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issuewild \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issuewild \"ssl.com\"\n  - 0 iodef \"mailto:support@devhost.io\"\n  - 0 issue \"comodoca.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications: []\n  mx: 1\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-24'\n    published: true\n    index:\n    - target: devhost.io\n      alpn:\n      - h2\n    agents: []\n"
source_yaml_url: https://artifacts.apis.io/devhost-io/security/devhost-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Web Hosting
- DNS
- MCP
- Email Hosting
- WordPress
- Static Sites
- AI Agents
---
