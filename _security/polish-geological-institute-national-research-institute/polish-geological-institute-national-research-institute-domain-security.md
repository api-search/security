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
  domain: pgi.gov.pl
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - globalsign
  - google
hosts:
- cert_expires: Mar 11 12:47:33 2027 GMT
  host: www.pgi.gov.pl
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Polish Geological Institute - National Research Institute Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Polish Geological Institute - National Research Institute, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Polish Geological Institute - National Research Institute
provider_slug: polish-geological-institute-national-research-institute
slug: polish-geological-institute-national-research-institute-domain-security
source_filename: polish-geological-institute-national-research-institute-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.pgi.gov.pl\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 11 12:47:33 2027 GMT\n  hsts: false\ndomains:\n- domain: pgi.gov.pl\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - globalsign\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/polish-geological-institute-national-research-institute/security/polish-geological-institute-national-research-institute-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Geology
- Research
- Poland
- Government
---
