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
  domain: land.gov.ua
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - microsoft
hosts:
- cert_expires: Jul  1 23:59:59 2027 GMT
  host: land.gov.ua
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: State Service of Ukraine for Geodesy, Cartography and Cadastre Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for State Service of Ukraine for Geodesy, Cartography and Cadastre, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: State Service of Ukraine for Geodesy, Cartography and Cadastre
provider_slug: state-service-of-ukraine-for-geodesy-cartography-and-cadastre
slug: state-service-of-ukraine-for-geodesy-cartography-and-cadastre-domain-security
source_filename: state-service-of-ukraine-for-geodesy-cartography-and-cadastre-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: land.gov.ua\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jul  1 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: land.gov.ua\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/state-service-of-ukraine-for-geodesy-cartography-and-cadastre/security/state-service-of-ukraine-for-geodesy-cartography-and-cadastre-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Government
- Geospatial
- GIS
- Cadastral
- Mapping
---
