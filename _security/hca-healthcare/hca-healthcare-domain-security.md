---
description: ''
domains:
- bimi: false
  caa:
  - 128 issue "digicert.com"
  - 128 issuewild "digicert.com"
  - 128 issuewild "awstrust.com"
  - 0 issue "pki.goog"
  - 128 issue "awstrust.com"
  - 128 issuewild "identrust.com"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: hcahealthcare.com
  mta_sts: false
  mx: 4
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - adobe
  - apple
  - cisco
  - microsoft
  - openai
hosts:
- cert_expires: Jun  5 16:24:47 2027 GMT
  host: hcahealthcare.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: HCA Healthcare Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for HCA Healthcare, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: HCA Healthcare
provider_slug: hca-healthcare
slug: hca-healthcare-domain-security
source_filename: hca-healthcare-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: hcahealthcare.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun  5 16:24:47 2027 GMT\n  hsts: null\ndomains:\n- domain: hcahealthcare.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 128 issue \"digicert.com\"\n  - 128 issuewild \"digicert.com\"\n  - 128 issuewild \"awstrust.com\"\n  - 0 issue \"pki.goog\"\n  - 128 issue \"awstrust.com\"\n  - 128 issuewild \"identrust.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - adobe\n  - apple\n  - cisco\n  - microsoft\n  - openai\n  mx: 4\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/hca-healthcare/security/hca-healthcare-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Healthcare
- Hospitals
- Medical
- Health Systems
- Fortune 100
- Patient Care
---
