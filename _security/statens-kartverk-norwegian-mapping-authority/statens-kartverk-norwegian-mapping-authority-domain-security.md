---
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "buypass.com"
  - 0 issue "digicert.com"
  - 0 iodef "mailto:security@kartverket.no"
  - 0 issuewild "digicert.com"
  - 0 issue "letsencrypt.org"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: kartverket.no
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - apple
  - atlassian
  - google
  - microsoft
  - miro
hosts:
- cert_expires: Jun  9 23:59:59 2027 GMT
  host: www.kartverket.no
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Statens kartverk - Norwegian Mapping Authority Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Statens kartverk - Norwegian Mapping Authority, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Statens kartverk - Norwegian Mapping Authority
provider_slug: statens-kartverk-norwegian-mapping-authority
slug: statens-kartverk-norwegian-mapping-authority-domain-security
source_filename: statens-kartverk-norwegian-mapping-authority-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.kartverket.no\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun  9 23:59:59 2027 GMT\n  hsts: false\ndomains:\n- domain: kartverket.no\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"buypass.com\"\n  - 0 issue \"digicert.com\"\n  - 0 iodef \"mailto:security@kartverket.no\"\n  - 0 issuewild \"digicert.com\"\n  - 0 issue \"letsencrypt.org\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - apple\n  - atlassian\n  - google\n  - microsoft\n  - miro\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/statens-kartverk-norwegian-mapping-authority/security/statens-kartverk-norwegian-mapping-authority-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
---
