---
description: ''
domains:
- bimi: false
  caa:
  - ;; connection timed out; no servers could be reached
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: malaga.eu
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  9 11:17:05 2027 GMT
  host: datosabiertos.malaga.eu
  hsts: true
  hsts_max_age: 15552000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Portal Datos Abiertos Ayuntamiento de Málaga Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Portal Datos Abiertos Ayuntamiento de Málaga, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.2); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Portal Datos Abiertos Ayuntamiento de Málaga
provider_slug: datosabiertos-malaga-eu
slug: datosabiertos-malaga-eu-domain-security
source_filename: datosabiertos-malaga-eu-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: datosabiertos.malaga.eu\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Feb  9 11:17:05 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\ndomains:\n- domain: malaga.eu\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - ;; connection timed out; no servers could be reached\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/datosabiertos-malaga-eu/security/datosabiertos-malaga-eu-domain-security.yml
summary_line: TLSv1.2 · HSTS · DMARC
tags:
- Open Data
- CKAN
- Data Catalog
- DCAT
- Government Data
- Open Data Portal
- Spain
---
