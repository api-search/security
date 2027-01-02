---
description: ''
domains:
- bimi: true
  caa:
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  - 0 issuewild "godaddy.com"
  - 0 iodef "mailto:domains@crackerbarrel.com"
  - 0 issue "amazon.com"
  - 0 issue "digicert.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: crackerbarrel.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - apple
  - atlassian
  - google
hosts:
- cert_expires: Feb 24 07:03:19 2027 GMT
  host: www.crackerbarrel.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Cracker Barrel Old Country Store Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Cracker Barrel Old Country Store, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Cracker Barrel Old Country Store
provider_slug: cracker-barrel-old-country-store
slug: cracker-barrel-old-country-store-domain-security
source_filename: cracker-barrel-old-country-store-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.crackerbarrel.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 24 07:03:19 2027 GMT\n  hsts: null\ndomains:\n- domain: crackerbarrel.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  - 0 issuewild \"godaddy.com\"\n  - 0 iodef \"mailto:domains@crackerbarrel.com\"\n  - 0 issue \"amazon.com\"\n  - 0 issue \"digicert.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - apple\n  - atlassian\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/cracker-barrel-old-country-store/security/cracker-barrel-old-country-store-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Country Store
- Dining
- Family Dining
- Gift Shops
- Loyalty Programs
- Mobile Ordering
- Restaurant
- Retail
- Southern Cuisine
- Fortune 1000
---
