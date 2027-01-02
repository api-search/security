---
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "pki.goog"
  - 0 issue "sectigo.com"
  - 0 issue "letsencrypt.org"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-23'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: superlogical.com
  mta_sts: true
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: true
  txt_verifications:
  - google
  - microsoft
  - notion
hosts:
- cert_expires: Feb 22 00:33:39 2027 GMT
  host: superlogical.com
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
name: Superlogical Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Superlogical, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Superlogical
provider_slug: superlogical
slug: superlogical-domain-security
source_filename: superlogical-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: superlogical.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 22 00:33:39 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: superlogical.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"pki.goog\"\n  - 0 issue \"sectigo.com\"\n  - 0 issue \"letsencrypt.org\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - microsoft\n  - notion\n  mx: 1\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-23'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/superlogical/security/superlogical-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Terminal
- Multiplexer
- Developer Tools
- Command Line
- Agents
- Self-Hosted
- MCP
---
