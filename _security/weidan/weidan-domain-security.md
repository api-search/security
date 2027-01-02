---
description: ''
domains:
- bimi: false
  caa:
  - shunt-h5.wdfangyi.com.
  - shunt-h5-fy06svb1.wdfangyi.com.
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: false
  domain: weidian.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - apple
  - globalsign
hosts:
- cert_expires: May 23 04:18:35 2027 GMT
  host: www.weidian.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Weidan Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Weidan, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.2); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: Weidan
provider_slug: weidan
slug: weidan-domain-security
source_filename: weidan-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.weidian.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: May 23 04:18:35 2027 GMT\n  hsts: false\ndomains:\n- domain: weidian.com\n  dnssec: true\n  dnssec_validated: false\n  caa:\n  - shunt-h5.wdfangyi.com.\n  - shunt-h5-fy06svb1.wdfangyi.com.\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - apple\n  - globalsign\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/weidan/security/weidan-domain-security.yml
summary_line: TLSv1.2 · DNSSEC · DMARC
tags:
- Company
---
