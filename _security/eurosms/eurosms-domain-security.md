---
description: ''
domains:
- bimi: false
  caa:
  - 0 issuewild "starfieldtech.com"
  - 0 iodef "mailto:caa@eurosms.com"
  - 0 issue "starfieldtech.com"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: eurosms.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications: []
hosts:
- host: eurosms.com
  https: false
  https_record:
    present: false
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: EuroSms Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for EuroSms, probed live across 1 host(s) and 1 registrable domain(s). Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: EuroSms
provider_slug: eurosms
slug: eurosms-domain-security
source_filename: eurosms-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: eurosms.com\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: eurosms.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issuewild \"starfieldtech.com\"\n  - 0 iodef \"mailto:caa@eurosms.com\"\n  - 0 issue \"starfieldtech.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications: []\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/eurosms/security/eurosms-domain-security.yml
summary_line: DMARC
tags:
- Company
- SMS
- Bulk Messaging
- Slovakia
---
