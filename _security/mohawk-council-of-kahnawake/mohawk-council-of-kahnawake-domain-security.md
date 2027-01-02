---
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: kahnawake.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - microsoft
hosts:
- cert_expires: Mar  6 13:29:45 2027 GMT
  host: kahnawake.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Mohawk Council of Kahnawake Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Mohawk Council of Kahnawake, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Mohawk Council of Kahnawake
provider_slug: mohawk-council-of-kahnawake
slug: mohawk-council-of-kahnawake-domain-security
source_filename: mohawk-council-of-kahnawake-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: kahnawake.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  6 13:29:45 2027 GMT\n  hsts: false\ndomains:\n- domain: kahnawake.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - microsoft\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/mohawk-council-of-kahnawake/security/mohawk-council-of-kahnawake-domain-security.yml
summary_line: TLSv1.3
tags:
- Community Services
- Social Assistance
- Land Management
- Housing
- Finance
- Public Safety
---
