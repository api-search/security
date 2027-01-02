---
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "amazon.com"
  - 0 issue "pki.goog"
  - 0 issue "letsencrypt.org"
  - 0 issue "digicert.com"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: encompasshealth.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - adobe
  - apple
  - cisco
  - docusign
  - facebook
  - google
  - microsoft
hosts:
- cert_expires: Mar 13 11:10:01 2027 GMT
  host: www.encompasshealth.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- host: developer.encompasshealth.com
  https: false
  https_record:
    present: false
- host: api.encompasshealth.com
  https: false
  https_record:
    present: false
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Encompass Health Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Encompass Health, probed live across 3 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Encompass Health
provider_slug: encompass-health
slug: encompass-health-domain-security
source_filename: encompass-health-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.encompasshealth.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 13 11:10:01 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: developer.encompasshealth.com\n  https_record:\n    present: false\n  https: false\n- host: api.encompasshealth.com\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: encompasshealth.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"amazon.com\"\n  - 0 issue \"pki.goog\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"digicert.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - adobe\n  - apple\n  - cisco\n  - docusign\n  - facebook\n  - google\n  - microsoft\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n   \
  \ published: false\n"
source_yaml_url: https://artifacts.apis.io/encompass-health/security/encompass-health-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Hospitals
- Post-Acute Care
- Healthcare
- Rehabilitation
---
