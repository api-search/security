---
description: ''
domains:
- bimi: false
  caa:
  - 0 iodef "mailto:csirt@bcb.gov.br"
  - 0 issue "certificados.serpro.gov.br"
  - 0 issue "globalsign.com"
  - 0 issue "digicert.com"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: bcb.gov.br
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - adobe
  - cisco
  - google
  - notion
hosts:
- cert_expires: Jun  4 23:59:59 2027 GMT
  host: www.bcb.gov.br
  hsts: true
  hsts_max_age: 16070400
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Banco Central do Brasil Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Banco Central do Brasil, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Banco Central do Brasil
provider_slug: banco-central-do-brasil
slug: banco-central-do-brasil-domain-security
source_filename: banco-central-do-brasil-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.bcb.gov.br\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun  4 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 16070400\ndomains:\n- domain: bcb.gov.br\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 iodef \"mailto:csirt@bcb.gov.br\"\n  - 0 issue \"certificados.serpro.gov.br\"\n  - 0 issue \"globalsign.com\"\n  - 0 issue \"digicert.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - adobe\n  - cisco\n  - google\n  - notion\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/banco-central-do-brasil/security/banco-central-do-brasil-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Finance
- Banking
- Central Bank
- Brazil
---
