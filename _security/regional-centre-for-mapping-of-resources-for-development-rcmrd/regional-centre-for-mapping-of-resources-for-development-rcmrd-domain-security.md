---
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: rcmrd.org
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - microsoft
hosts:
- cert_expires: Feb  5 10:43:52 2027 GMT
  host: rcmrd.org
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Regional Centre for Mapping of Resources for Development (RCMRD) Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Regional Centre for Mapping of Resources for Development (RCMRD), probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Regional Centre for Mapping of Resources for Development (RCMRD)
provider_slug: regional-centre-for-mapping-of-resources-for-development-rcmrd
slug: regional-centre-for-mapping-of-resources-for-development-rcmrd-domain-security
source_filename: regional-centre-for-mapping-of-resources-for-development-rcmrd-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: rcmrd.org\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  5 10:43:52 2027 GMT\n  hsts: false\ndomains:\n- domain: rcmrd.org\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/regional-centre-for-mapping-of-resources-for-development-rcmrd/security/regional-centre-for-mapping-of-resources-for-development-rcmrd-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Geospatial
- Intergovernmental
- Africa
- Development
---
