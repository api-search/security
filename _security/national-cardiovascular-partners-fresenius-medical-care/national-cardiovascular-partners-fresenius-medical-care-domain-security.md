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
  dnssec: false
  dnssec_validated: false
  domain: ncplp.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - adobe
  - microsoft
hosts:
- host: ncplp.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_cert_error: '[SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed: Hostname mismatch, certificate is not valid for ''ncplp.com''.'
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: National Cardiovascular Partners (Fresenius Medical Care) Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for National Cardiovascular Partners (Fresenius Medical Care), probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS; 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: National Cardiovascular Partners (Fresenius Medical Care)
provider_slug: national-cardiovascular-partners-fresenius-medical-care
slug: national-cardiovascular-partners-fresenius-medical-care-domain-security
source_filename: national-cardiovascular-partners-fresenius-medical-care-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: ncplp.com\n  https_record:\n    present: false\n  https: true\n  tls_cert_error: '[SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed: Hostname mismatch,\n    certificate is not valid for ''ncplp.com''.'\n  hsts: null\ndomains:\n- domain: ncplp.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - adobe\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/national-cardiovascular-partners-fresenius-medical-care/security/national-cardiovascular-partners-fresenius-medical-care-domain-security.yml
summary_line: DMARC
tags:
- Company
- Healthcare
- Cardiovascular
- Cardiac Catheterization
- Ambulatory Surgery
- Medical Services
- Fresenius Medical Care
---
