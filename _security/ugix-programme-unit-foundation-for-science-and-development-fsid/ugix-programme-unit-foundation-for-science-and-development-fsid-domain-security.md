---
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: fsid-iisc.in
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - apple
hosts:
- cert_expires: Mar  8 05:20:05 2027 GMT
  host: www.fsid-iisc.in
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: UGIX Programme Unit, Foundation for Science and Development (FSID) Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for UGIX Programme Unit, Foundation for Science and Development (FSID), probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: UGIX Programme Unit, Foundation for Science and Development (FSID)
provider_slug: ugix-programme-unit-foundation-for-science-and-development-fsid
slug: ugix-programme-unit-foundation-for-science-and-development-fsid-domain-security
source_filename: ugix-programme-unit-foundation-for-science-and-development-fsid-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.fsid-iisc.in\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  8 05:20:05 2027 GMT\n  hsts: false\ndomains:\n- domain: fsid-iisc.in\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - apple\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/ugix-programme-unit-foundation-for-science-and-development-fsid/security/ugix-programme-unit-foundation-for-science-and-development-fsid-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Research
- Innovation
- Science
- Technology
---
