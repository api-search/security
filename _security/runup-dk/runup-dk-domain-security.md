---
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: runup.dk
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb  7 07:05:00 2027 GMT
  host: runup.dk
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- host: api.runup.dk
  hsts: null
  https: true
  https_record:
    present: false
  tls_cert_error: '[SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed: Hostname mismatch, certificate is not valid for ''api.runup.d'
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Emil Hyltoft Eriksen Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Emil Hyltoft Eriksen, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Emil Hyltoft Eriksen
provider_slug: runup-dk
slug: runup-dk-domain-security
source_filename: runup-dk-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: runup.dk\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  7 07:05:00 2027 GMT\n  hsts: false\n- host: api.runup.dk\n  https_record:\n    present: false\n  https: true\n  tls_cert_error: '[SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed: Hostname mismatch,\n    certificate is not valid for ''api.runup.d'\n  hsts: null\ndomains:\n- domain: runup.dk\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications: []\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/runup-dk/security/runup-dk-domain-security.yml
summary_line: TLSv1.3 · DNSSEC · DMARC
tags:
- Technology
- Artificial Intelligence
- Web Development
- Photography
- Danish
---
