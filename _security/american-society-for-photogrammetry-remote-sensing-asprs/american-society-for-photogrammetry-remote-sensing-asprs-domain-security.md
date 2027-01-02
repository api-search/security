---
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: asprs.org
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - facebook
  - google
hosts:
- cert_expires: Feb  1 18:37:33 2027 GMT
  host: www.asprs.org
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: American Society for Photogrammetry & Remote Sensing (ASPRS) Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for American Society for Photogrammetry & Remote Sensing (ASPRS), probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: American Society for Photogrammetry & Remote Sensing (ASPRS)
provider_slug: american-society-for-photogrammetry-remote-sensing-asprs
slug: american-society-for-photogrammetry-remote-sensing-asprs-domain-security
source_filename: american-society-for-photogrammetry-remote-sensing-asprs-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.asprs.org\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  1 18:37:33 2027 GMT\n  hsts: null\ndomains:\n- domain: asprs.org\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - facebook\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/american-society-for-photogrammetry-remote-sensing-asprs/security/american-society-for-photogrammetry-remote-sensing-asprs-domain-security.yml
summary_line: TLSv1.3
tags:
- Geospatial
- Photogrammetry
- Remote Sensing
- Standards
- Education
---
