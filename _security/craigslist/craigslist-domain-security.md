---
description: ''
domains:
- bimi: true
  caa:
  - 0 iodef "mailto:security@craigslist.org"
  - 0 issue "digicert.com"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: craigslist.org
  mta_sts: true
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: true
  txt_verifications:
  - cisco
  - google
hosts:
- cert_expires: Jan 31 23:59:59 2027 GMT
  host: www.craigslist.org
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Craigslist Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Craigslist, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.2); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Craigslist
provider_slug: craigslist
slug: craigslist-domain-security
source_filename: craigslist-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.craigslist.org\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Jan 31 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: craigslist.org\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 iodef \"mailto:security@craigslist.org\"\n  - 0 issue \"digicert.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - cisco\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/craigslist/security/craigslist-domain-security.yml
summary_line: TLSv1.2 · HSTS · DMARC
tags:
- Company
- Classifieds
- Marketplace
- Job
- Housing
- Community
---
