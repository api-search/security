---
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "buypass.com"
  - 0 issue "letsencrypt.org"
  - 0 iodef "mailto:dev@songsterr.com"
  - 0 issue "amazon.com"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: songsterr.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  8 22:03:07 2027 GMT
  host: www.songsterr.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Songsterr Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Songsterr, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: Songsterr
provider_slug: songsterr
slug: songsterr-domain-security
source_filename: songsterr-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.songsterr.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  8 22:03:07 2027 GMT\n  hsts: null\ndomains:\n- domain: songsterr.com\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issue \"buypass.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 iodef \"mailto:dev@songsterr.com\"\n  - 0 issue \"amazon.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/songsterr/security/songsterr-domain-security.yml
summary_line: TLSv1.3 · DNSSEC · DMARC
tags:
- Music
- Public APIs
---
