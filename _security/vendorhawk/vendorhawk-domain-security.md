---
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "digicert.com"
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: vendorhawk.co
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- host: vendorhawk.co
  hsts: null
  https: true
  https_record:
    present: false
  tls_cert_error: '[SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed: Hostname mismatch, certificate is not valid for ''vendorhawk.'
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: VendorHawk Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for VendorHawk, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS; 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: VendorHawk
provider_slug: vendorhawk
slug: vendorhawk-domain-security
source_filename: vendorhawk-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: vendorhawk.co\n  https_record:\n    present: false\n  https: true\n  tls_cert_error: '[SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed: Hostname mismatch,\n    certificate is not valid for ''vendorhawk.'\n  hsts: null\ndomains:\n- domain: vendorhawk.co\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"digicert.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/vendorhawk/security/vendorhawk-domain-security.yml
summary_line: no transport/DNS hardening detected
tags:
- Company
- SaaS Management
- Vendor Management
- Subscription Management
- Software Spend
- Acquired
- ServiceNow
---
