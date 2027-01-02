---
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: instapaper.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jun 19 16:00:44 2027 GMT
  host: instapaper.com
  hsts: true
  hsts_max_age: 631138519
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jun 19 16:00:44 2027 GMT
  host: www.instapaper.com
  hsts: true
  hsts_max_age: 631138519
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Instapaper Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Instapaper, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Instapaper
provider_slug: instapaper
slug: instapaper-domain-security
source_filename: instapaper-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: instapaper.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 19 16:00:44 2027 GMT\n  hsts: true\n  hsts_max_age: 631138519\n- host: www.instapaper.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 19 16:00:44 2027 GMT\n  hsts: true\n  hsts_max_age: 631138519\ndomains:\n- domain: instapaper.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/instapaper/security/instapaper-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Read-it-Later
- Productivity
- Web Service
- Bookmarking
---
