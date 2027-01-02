---
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "ssl.com"
  - 0 issue "startcomca.com"
  - 0 issue "thawte.com"
  - 0 issue "geotrust.com"
  - 0 issue "symantec.com"
  - 0 issue "certsign.ro"
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: ba.gov.br
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - adobe
  - google
  - microsoft
hosts:
- host: dados.ba.gov.br
  https: false
  https_record:
    present: false
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Bahia Open Data Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Bahia Open Data, probed live across 1 host(s) and 1 registrable domain(s). Email/DNS controls: DNSSEC present, SPF present, DMARC absent.'
provider_name: Bahia Open Data
provider_slug: dados-ba-gov-br
slug: dados-ba-gov-br-domain-security
source_filename: dados-ba-gov-br-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: dados.ba.gov.br\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: ba.gov.br\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issue \"ssl.com\"\n  - 0 issue \"startcomca.com\"\n  - 0 issue \"thawte.com\"\n  - 0 issue \"geotrust.com\"\n  - 0 issue \"symantec.com\"\n  - 0 issue \"certsign.ro\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - adobe\n  - google\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/dados-ba-gov-br/security/dados-ba-gov-br-domain-security.yml
summary_line: DNSSEC
tags:
- Open Data
- CKAN
- Data Catalog
- DCAT
- Government Data
- Open Data Portal
- State Government
- Brazil
---
