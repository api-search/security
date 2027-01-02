---
description: ''
domains:
- bimi: false
  caa:
  - cloudproxy.gov.mt.
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: false
  domain: data.gov.mt
  mta_sts: false
  mx: 1
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 10 09:29:10 2027 GMT
  host: portal.data.gov.mt
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 10 09:29:10 2027 GMT
  host: msdi.data.gov.mt
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: data.gov.mt (Open Data Malta) Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for data.gov.mt (Open Data Malta), probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF absent, DMARC absent.'
provider_name: data.gov.mt (Open Data Malta)
provider_slug: data-gov-mt
slug: data-gov-mt-domain-security
source_filename: data-gov-mt-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: portal.data.gov.mt\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 10 09:29:10 2027 GMT\n  hsts: null\n- host: msdi.data.gov.mt\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 10 09:29:10 2027 GMT\n  hsts: null\ndomains:\n- domain: data.gov.mt\n  dnssec: true\n  dnssec_validated: false\n  caa:\n  - cloudproxy.gov.mt.\n  spf: false\n  txt_verifications: []\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/data-gov-mt/security/data-gov-mt-domain-security.yml
summary_line: TLSv1.3 · DNSSEC
tags:
- Open Data
- Custom Platform
- DCAT-AP
- Government Data
- National Government
- Malta
- Europe
---
