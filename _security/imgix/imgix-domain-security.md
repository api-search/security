---
api_specs:
- filename: imgix-sources-api-openapi.yml
  format: yaml
  label: Imgix Sources API
  slug: imgix-sources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/imgix/openapi/imgix-sources-api-openapi.yml
description: ''
domains:
- bimi: true
  caa:
  - 0 issue "globalsign.com"
  - 0 issuewild "globalsign.com"
  - 0 issue "sectigo.com"
  - 0 issue "digicert.com"
  - 0 iodef "mailto:security@imgix.com"
  - 0 issuewild "digicert.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: imgix.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - atlassian
  - dropbox
  - google
  - openai
hosts:
- cert_expires: Feb 11 09:36:48 2027 GMT
  host: imgix.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 17 05:17:05 2027 GMT
  host: docs.imgix.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 11 10:57:21 2027 GMT
  host: api.imgix.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Imgix Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Imgix, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Imgix
provider_slug: imgix
slug: imgix-domain-security
source_filename: imgix-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: imgix.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 11 09:36:48 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.imgix.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 17 05:17:05 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.imgix.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 11 10:57:21 2027 GMT\n  hsts: null\ndomains:\n- domain: imgix.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"globalsign.com\"\n  - 0 issuewild \"globalsign.com\"\n  - 0 issue \"sectigo.com\"\n  - 0 issue \"digicert.com\"\n  - 0 iodef \"mailto:security@imgix.com\"\n  - 0 issuewild \"digicert.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n\
  \  - atlassian\n  - dropbox\n  - google\n  - openai\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/imgix/security/imgix-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- CDN
- Image Optimization
- Image Processing
- Media
---
