---
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "globalsign.com"
  - 0 issue "digicert.com"
  - 0 iodef "mailto:csirt@bcb.gov.br"
  - 0 issue "certificados.serpro.gov.br"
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
  host: dadosabertos.bcb.gov.br
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Brazil Central Bank Open Data Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Brazil Central Bank Open Data, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Brazil Central Bank Open Data
provider_slug: brazil-central-bank-open-data
slug: brazil-central-bank-open-data-domain-security
source_filename: brazil-central-bank-open-data-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: dadosabertos.bcb.gov.br\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun  4 23:59:59 2027 GMT\n  hsts: false\ndomains:\n- domain: bcb.gov.br\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"globalsign.com\"\n  - 0 issue \"digicert.com\"\n  - 0 iodef \"mailto:csirt@bcb.gov.br\"\n  - 0 issue \"certificados.serpro.gov.br\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - adobe\n  - cisco\n  - google\n  - notion\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/brazil-central-bank-open-data/security/brazil-central-bank-open-data-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Government
- Public APIs
---
