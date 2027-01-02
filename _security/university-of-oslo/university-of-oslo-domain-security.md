---
description: ''
domains:
- bimi: false
  caa:
  - 0 iodef "mailto:cert@uio.no"
  - 0 issuewild "harica.gr"
  - 0 issue "harica.gr"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: uio.no
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - apple
  - dropbox
  - google
  - miro
hosts:
- cert_expires: May 29 20:33:36 2027 GMT
  host: data.uio.no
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
name: University of Oslo Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for University of Oslo, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: University of Oslo
provider_slug: university-of-oslo
slug: university-of-oslo-domain-security
source_filename: university-of-oslo-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: data.uio.no\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 29 20:33:36 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: uio.no\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 iodef \"mailto:cert@uio.no\"\n  - 0 issuewild \"harica.gr\"\n  - 0 issue \"harica.gr\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - apple\n  - dropbox\n  - google\n  - miro\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/university-of-oslo/security/university-of-oslo-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Open Data
- Public APIs
---
