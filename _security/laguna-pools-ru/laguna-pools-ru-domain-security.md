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
  domain: laguna-pools.ru
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: none
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 19 10:46:03 2027 GMT
  host: laguna-pools.ru
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Laguna Pools Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Laguna Pools, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Laguna Pools
provider_slug: laguna-pools-ru
slug: laguna-pools-ru-domain-security
source_filename: laguna-pools-ru-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: laguna-pools.ru\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 19 10:46:03 2027 GMT\n  hsts: false\ndomains:\n- domain: laguna-pools.ru\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: none\n  txt_verifications: []\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/laguna-pools-ru/security/laguna-pools-ru-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Pools
- Manufacturing
- Composite
- Russia
---
