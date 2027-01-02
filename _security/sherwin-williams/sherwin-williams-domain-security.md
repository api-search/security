---
description: ''
domains:
- bimi: false
  caa:
  - 128 issue "digicert.com"
  - 128 issue "letsencrypt.org"
  - 128 issue "entrust.net"
  - 0 issue "awstrust.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: sherwin-williams.com
  mta_sts: false
  mx: 6
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: true
  txt_verifications:
  - facebook
  - google
  - microsoft
hosts:
- cert_expires: May  5 23:59:59 2027 GMT
  host: www.sherwin-williams.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: May  5 23:59:59 2027 GMT
  host: suppliers.sherwin-williams.com
  hsts: true
  hsts_max_age: 15768000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Sherwin-Williams Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Sherwin-Williams, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Sherwin-Williams
provider_slug: sherwin-williams
slug: sherwin-williams-domain-security
source_filename: sherwin-williams-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.sherwin-williams.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May  5 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: suppliers.sherwin-williams.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May  5 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 15768000\ndomains:\n- domain: sherwin-williams.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 128 issue \"digicert.com\"\n  - 128 issue \"letsencrypt.org\"\n  - 128 issue \"entrust.net\"\n  - 0 issue \"awstrust.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - facebook\n  - google\n  - microsoft\n  mx: 6\n  null_mx: false\n  mta_sts: false\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/sherwin-williams/security/sherwin-williams-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- B2B
- Construction
- Fortune 500
- Paints
- Retail
- Supply Chain
---
