---
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "microsoft.com"
  - 0 iodef "mailto:abuse@avinor.no"
  - 0 issue "pki.goog"
  - 0 issue "www.digicert.com"
  - 0 issuewild "www.digicert.com"
  - 0 issue "letsencrypt.org"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: avinor.no
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - adobe
  - amazon-ses
  - anthropic
  - apple
  - google
  - microsoft
  - miro
hosts:
- cert_expires: Jan 26 12:42:46 2027 GMT
  host: avinor.no
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Avinor Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Avinor, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Avinor
provider_slug: avinor
slug: avinor-domain-security
source_filename: avinor-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: avinor.no\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 26 12:42:46 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: avinor.no\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issue \"microsoft.com\"\n  - 0 iodef \"mailto:abuse@avinor.no\"\n  - 0 issue \"pki.goog\"\n  - 0 issue \"www.digicert.com\"\n  - 0 issuewild \"www.digicert.com\"\n  - 0 issue \"letsencrypt.org\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - adobe\n  - amazon-ses\n  - anthropic\n  - apple\n  - google\n  - microsoft\n  - miro\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/avinor/security/avinor-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Aviation
- Airport
- Norway
- Transportation
- Infrastructure
- Company
---
