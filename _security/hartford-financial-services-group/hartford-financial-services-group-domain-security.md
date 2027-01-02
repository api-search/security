---
description: ''
domains:
- bimi: true
  caa:
  - 0 iodef "mailto:certnotification@thehartford.com"
  - 0 issuewild "identrust.com"
  - 0 issue "identrust.com"
  - 0 issue "digicert.com"
  - 0 issuewild "digicert.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: thehartford.com
  mta_sts: false
  mx: 4
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - cisco
  - docusign
  - facebook
  - google
  - microsoft
hosts:
- cert_expires: May 20 17:45:39 2027 GMT
  host: www.thehartford.com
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
name: Hartford Financial Services Group Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Hartford Financial Services Group, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Hartford Financial Services Group
provider_slug: hartford-financial-services-group
slug: hartford-financial-services-group-domain-security
source_filename: hartford-financial-services-group-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.thehartford.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 20 17:45:39 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: thehartford.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 iodef \"mailto:certnotification@thehartford.com\"\n  - 0 issuewild \"identrust.com\"\n  - 0 issue \"identrust.com\"\n  - 0 issue \"digicert.com\"\n  - 0 issuewild \"digicert.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - cisco\n  - docusign\n  - facebook\n  - google\n  - microsoft\n  mx: 4\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/hartford-financial-services-group/security/hartford-financial-services-group-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Fortune 500
- Insurance
- Property and Casualty
- Group Benefits
- Mutual Funds
- Financial Services
---
