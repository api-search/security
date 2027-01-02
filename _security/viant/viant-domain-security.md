---
description: ''
domains:
- bimi: false
  caa:
  - 128 issue "digicert.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-24'
    published: false
  dnssec: true
  dnssec_validated: false
  domain: viant.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - microsoft
hosts:
- host: www.viant.com
  https: false
  https_record:
    present: false
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Viant Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Viant, probed live across 1 host(s) and 1 registrable domain(s). Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Viant
provider_slug: viant
slug: viant-domain-security
source_filename: viant-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.viant.com\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: viant.com\n  dnssec: true\n  dnssec_validated: false\n  caa:\n  - 128 issue \"digicert.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - microsoft\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/viant/security/viant-domain-security.yml
summary_line: DNSSEC · DMARC
tags:
- Company
---
