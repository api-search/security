---
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "letsencrypt.org"
  - 0 issue "trust-provider.com"
  - 0 issue "usertrust.com"
  - 0 issuewild "amazonaws.com"
  - 0 issuewild "harica.gr"
  - 0 issuewild "trust-provider.com"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: eurac.edu
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - facebook
  - google
  - openai
hosts:
- host: maps.eurac.edu
  https: false
  https_record:
    present: false
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Eurac Research Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Eurac Research, probed live across 1 host(s) and 1 registrable domain(s). Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Eurac Research
provider_slug: eurac-research
slug: eurac-research-domain-security
source_filename: eurac-research-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: maps.eurac.edu\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: eurac.edu\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"trust-provider.com\"\n  - 0 issue \"usertrust.com\"\n  - 0 issuewild \"amazonaws.com\"\n  - 0 issuewild \"harica.gr\"\n  - 0 issuewild \"trust-provider.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - facebook\n  - google\n  - openai\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/eurac-research/security/eurac-research-domain-security.yml
summary_line: DMARC
tags:
- Geospatial
- OGC
- WMS
- WFS
- Open Access
- GIS
---
