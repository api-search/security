---
description: ''
domains:
- bimi: false
  caa:
  - 8c40cqyg.up.railway.app.
  dmarc: false
  dns_aid:
    checked: '2026-12-24'
    published: false
  dnssec: true
  dnssec_validated: false
  domain: elytrack.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- host: elytrack.io
  hsts: null
  https: true
  https_record:
    present: false
  tls_cert_error: '[SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed: Hostname mismatch, certificate is not valid for ''elytrack.io'
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Elytrack Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Elytrack, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS; 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC absent.'
provider_name: Elytrack
provider_slug: elytrack-io
slug: elytrack-io-domain-security
source_filename: elytrack-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: elytrack.io\n  https_record:\n    present: false\n  https: true\n  tls_cert_error: '[SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed: Hostname mismatch,\n    certificate is not valid for ''elytrack.io'\n  hsts: null\ndomains:\n- domain: elytrack.io\n  dnssec: true\n  dnssec_validated: false\n  caa:\n  - 8c40cqyg.up.railway.app.\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/elytrack-io/security/elytrack-io-domain-security.yml
summary_line: DNSSEC
tags:
- Company
- Blockchain
- Crypto-Analytics
- Hyperliquid
- Wallet Tracking
- MCP
---
