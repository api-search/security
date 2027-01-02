---
description: ''
domains:
- bimi: false
  caa:
  - waf.c.ximalaya.com.
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: false
  domain: ximalaya.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 20 09:56:09 2027 GMT
  host: www.ximalaya.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
- cert_expires: Feb 20 09:56:09 2027 GMT
  host: open.ximalaya.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
- host: api.ximalaya.com
  https: false
  https_record:
    present: false
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Ximalaya Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Ximalaya, probed live across 3 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.2); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC absent.'
provider_name: Ximalaya
provider_slug: ximalaya
slug: ximalaya-domain-security
source_filename: ximalaya-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.ximalaya.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Feb 20 09:56:09 2027 GMT\n  hsts: false\n- host: open.ximalaya.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Feb 20 09:56:09 2027 GMT\n  hsts: false\n- host: api.ximalaya.com\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: ximalaya.com\n  dnssec: true\n  dnssec_validated: false\n  caa:\n  - waf.c.ximalaya.com.\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/ximalaya/security/ximalaya-domain-security.yml
summary_line: TLSv1.2 · DNSSEC
tags:
- Company
- Audio
- Podcasts
- Audiobooks
- Media
- Content Distribution
- Streaming
- China
- Entertainment
---
