---
description: ''
domains:
- bimi: false
  caa:
  - 128 issue "letsencrypt.org"
  - 128 issue "awstrust.com"
  - 128 issue "digicert.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: sentry.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - adobe
  - apple
  - atlassian
  - dropbox
  - facebook
  - google
  - microsoft
hosts:
- cert_expires: Jan 11 13:30:52 2027 GMT
  host: www.sentry.com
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
name: Sentry Insurance Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Sentry Insurance, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Sentry Insurance
provider_slug: sentry-insurance-group
slug: sentry-insurance-group-domain-security
source_filename: sentry-insurance-group-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.sentry.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 11 13:30:52 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: sentry.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 128 issue \"letsencrypt.org\"\n  - 128 issue \"awstrust.com\"\n  - 128 issue \"digicert.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - adobe\n  - apple\n  - atlassian\n  - dropbox\n  - facebook\n  - google\n  - microsoft\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/sentry-insurance-group/security/sentry-insurance-group-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Fortune 1000
- Insurance
- Property and Casualty
- Commercial Insurance
- Workers Compensation
- Auto Insurance
- Retirement
- Annuities
- Mutual Insurance
- Financial Services
- Trucking
- Wisconsin
- United States
---
