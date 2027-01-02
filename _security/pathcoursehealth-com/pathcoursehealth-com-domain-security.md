---
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "digicert.com"
  - 0 issuewild "digicert.com"
  - 0 issuewild "amazontrust.com"
  - 0 issuewild "sectigo.com"
  - 0 issue "amazon.com"
  - 0 issue "sectigo.com"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-30'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: pathcoursehealth.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- host: pathcoursehealth.com
  https: false
  https_record:
    present: false
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: PathCourse Health (PCH) Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for PathCourse Health (PCH), probed live across 1 host(s) and 1 registrable domain(s). Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: PathCourse Health (PCH)
provider_slug: pathcoursehealth-com
slug: pathcoursehealth-com-domain-security
source_filename: pathcoursehealth-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-30'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: pathcoursehealth.com\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: pathcoursehealth.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"digicert.com\"\n  - 0 issuewild \"digicert.com\"\n  - 0 issuewild \"amazontrust.com\"\n  - 0 issuewild \"sectigo.com\"\n  - 0 issue \"amazon.com\"\n  - 0 issue \"sectigo.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-30'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/pathcoursehealth-com/security/pathcoursehealth-com-domain-security.yml
summary_line: DMARC
tags:
- Company
---
