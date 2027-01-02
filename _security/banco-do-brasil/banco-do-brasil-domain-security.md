---
description: ''
domains:
- bimi: false
  caa:
  - 0 issuewild "soluti.com.br"
  - 0 issuewild "sectigo.com"
  - 0 issuewild "globalsign.com"
  - 0 issuewild "digicert.com"
  - 0 issuewild "comodoca.com"
  - 0 issuewild "certisign.com.br"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: bb.com.br
  mta_sts: false
  mx: 1
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Apr  2 23:59:59 2027 GMT
  host: developers.bb.com.br
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Banco do Brasil Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Banco do Brasil, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF absent, DMARC present (p=reject).'
provider_name: Banco do Brasil
provider_slug: banco-do-brasil
slug: banco-do-brasil-domain-security
source_filename: banco-do-brasil-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: developers.bb.com.br\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr  2 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: bb.com.br\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issuewild \"soluti.com.br\"\n  - 0 issuewild \"sectigo.com\"\n  - 0 issuewild \"globalsign.com\"\n  - 0 issuewild \"digicert.com\"\n  - 0 issuewild \"comodoca.com\"\n  - 0 issuewild \"certisign.com.br\"\n  spf: false\n  txt_verifications: []\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/banco-do-brasil/security/banco-do-brasil-domain-security.yml
summary_line: TLSv1.3 · DNSSEC · DMARC
tags:
- Finance
- Public APIs
---
