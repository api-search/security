---
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: noctuasky.com
  mta_sts: false
  mx: 1
  null_mx: true
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications: []
hosts:
- host: api.noctuasky.com
  https: false
  https_record:
    present: false
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Noctua Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Noctua, probed live across 1 host(s) and 1 registrable domain(s). Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Noctua
provider_slug: noctua
slug: noctua-domain-security
source_filename: noctua-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: api.noctuasky.com\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: noctuasky.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications: []\n  mx: 1\n  null_mx: true\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/noctua/security/noctua-domain-security.yml
summary_line: DMARC
tags:
- Public APIs
- Astronomy
---
