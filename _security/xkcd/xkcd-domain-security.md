---
description: ''
domains:
- bimi: false
  caa:
  - 128 issue "globalsign.com"
  - 128 issuewild "globalsign.com"
  - 128 issue "letsencrypt.org"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: xkcd.com
  mta_sts: false
  mx: 7
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Jun 12 21:06:14 2027 GMT
  host: xkcd.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: xkcd Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for xkcd, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.2); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: xkcd
provider_slug: xkcd
slug: xkcd-domain-security
source_filename: xkcd-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: xkcd.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Jun 12 21:06:14 2027 GMT\n  hsts: false\ndomains:\n- domain: xkcd.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 128 issue \"globalsign.com\"\n  - 128 issuewild \"globalsign.com\"\n  - 128 issue \"letsencrypt.org\"\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 7\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/xkcd/security/xkcd-domain-security.yml
summary_line: TLSv1.2 · DMARC
tags:
- Public APIs
- Comics
---
