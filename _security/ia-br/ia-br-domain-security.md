---
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-30'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: ia.br
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- host: ia.br
  https: false
  https_record:
    present: false
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: cnpj.ia.br Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for cnpj.ia.br, probed live across 1 host(s) and 1 registrable domain(s). Email/DNS controls: DNSSEC present, SPF absent, DMARC absent.'
provider_name: cnpj.ia.br
provider_slug: ia-br
slug: ia-br-domain-security
source_filename: ia-br-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-30'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: ia.br\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: ia.br\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-30'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/ia-br/security/ia-br-domain-security.yml
summary_line: DNSSEC
tags:
- Company
---
