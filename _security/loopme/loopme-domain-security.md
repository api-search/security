---
api_specs:
- filename: loopme-ad-serving-api-openapi.yml
  format: yaml
  label: LoopMe S2S Ad Serving API
  slug: loopme-ad-serving-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/loopme/openapi/loopme-ad-serving-api-openapi.yml
- filename: loopme-advertiser-reporting-api-openapi.yml
  format: yaml
  label: LoopMe Advertiser Reporting API
  slug: loopme-advertiser-reporting-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/loopme/openapi/loopme-advertiser-reporting-api-openapi.yml
- filename: loopme-publisher-reporting-api-openapi.yml
  format: yaml
  label: LoopMe Publisher Reporting API
  slug: loopme-publisher-reporting-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/loopme/openapi/loopme-publisher-reporting-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 iodef "mailto:devops@loopme.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: loopme.cool
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
- bimi: false
  caa:
  - 0 issue "sectigo.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  - 0 iodef "mailto:devops@loopme.com"
  - 0 issue "digicert.com"
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: loopme.me
  mta_sts: false
  mx: 0
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- host: loopme.cool
  https: false
  https_record:
    present: false
- cert_expires: Jan 27 03:54:50 2027 GMT
  host: wiki.loopme.cool
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 15 06:49:33 2027 GMT
  host: loopme.me
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: LoopMe Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for LoopMe, probed live across 3 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: LoopMe
provider_slug: loopme
slug: loopme-domain-security
source_filename: loopme-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: loopme.cool\n  https_record:\n    present: false\n  https: false\n- host: wiki.loopme.cool\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 27 03:54:50 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: loopme.me\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 15 06:49:33 2027 GMT\n  hsts: false\ndomains:\n- domain: loopme.cool\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 iodef \"mailto:devops@loopme.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: loopme.me\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"\
  sectigo.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  - 0 iodef \"mailto:devops@loopme.com\"\n  - 0 issue \"digicert.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/loopme/security/loopme-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Company
- Advertising
- AdTech
- Mobile Advertising
- CTV
- Reporting
- Programmatic
- Ai Enterprise Software
- SDK
---
