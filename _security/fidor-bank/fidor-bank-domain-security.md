---
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: fidor.de
  mta_sts: false
  mx: 1
  null_mx: true
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Mar 17 01:57:06 2027 GMT
  host: fidor.de
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- host: api.fidor.de
  hsts: null
  https: true
  https_record:
    present: false
  tls_cert_error: '[SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed: Hostname mismatch, certificate is not valid for ''api.fidor.d'
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Fidor Bank Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Fidor Bank, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: Fidor Bank
provider_slug: fidor-bank
slug: fidor-bank-domain-security
source_filename: fidor-bank-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: fidor.de\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 17 01:57:06 2027 GMT\n  hsts: false\n- host: api.fidor.de\n  https_record:\n    present: false\n  https: true\n  tls_cert_error: '[SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed: Hostname mismatch,\n    certificate is not valid for ''api.fidor.d'\n  hsts: null\ndomains:\n- domain: fidor.de\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 1\n  null_mx: true\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/fidor-bank/security/fidor-bank-domain-security.yml
summary_line: TLSv1.3
tags:
- Company
- Fintech
- Banking
- Banking as a Service
- Open Banking
- Digital Bank
- Neobank
- Germany
- Retired
---
