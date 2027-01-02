---
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "trustasia.com"
  - 0 issuewild "emsign.com"
  - 0 issuewild "globalsign.com"
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "ssl.com"
  - 0 issuewild "trustasia.com"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: ozon.ru
  mta_sts: false
  mx: 4
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - amazon-ses
  - facebook
  - globalsign
  - google
  - microsoft
  - miro
hosts:
- cert_expires: May 10 10:31:05 2027 GMT
  host: ozon.ru
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  8 02:59:59 2027 GMT
  host: docs.ozon.ru
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: May 10 10:31:05 2027 GMT
  host: api-seller.ozon.ru
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: OZON.ru Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for OZON.ru, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: OZON.ru
provider_slug: ozonru
slug: ozonru-domain-security
source_filename: ozonru-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: ozon.ru\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 10 10:31:05 2027 GMT\n  hsts: null\n- host: docs.ozon.ru\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  8 02:59:59 2027 GMT\n  hsts: null\n- host: api-seller.ozon.ru\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 10 10:31:05 2027 GMT\n  hsts: null\ndomains:\n- domain: ozon.ru\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"trustasia.com\"\n  - 0 issuewild \"emsign.com\"\n  - 0 issuewild \"globalsign.com\"\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"ssl.com\"\n  - 0 issuewild \"trustasia.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - amazon-ses\n  - facebook\n  - globalsign\n  - google\n  - microsoft\n  - miro\n\
  \  mx: 4\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/ozonru/security/ozonru-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Retail
- E-Commerce
- Marketplace
- Seller API
- Russia
- Logistics
---
