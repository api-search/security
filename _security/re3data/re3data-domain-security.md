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
  domain: re3data.org
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Mar  4 16:58:12 2027 GMT
  host: www.re3data.org
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- host: api.re3data.org
  https: false
  https_record:
    present: false
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: re3data Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for re3data, probed live across 2 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: re3data
provider_slug: re3data
slug: re3data-domain-security
source_filename: re3data-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.re3data.org\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  4 16:58:12 2027 GMT\n  hsts: false\n- host: api.re3data.org\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: re3data.org\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/re3data/security/re3data-domain-security.yml
summary_line: TLSv1.3
tags:
- Company
- Data
- Registry
- Open Science
- Metadata
- Research
---
