---
api_specs:
- filename: splashthat-api.postman_collection.json
  format: json
  label: Splash API
  slug: splash-api
  spec_type: Postman
  url: https://artifacts.apis.io/splashthat/postman/splashthat-api.postman_collection.json
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "pki.goog"
  - 0 issuewild "amazon.com"
  - 0 issuewild "letsencrypt.org"
  - 0 iodef "mailto:security@splashthat.com"
  - 0 issue "amazon.com"
  - 0 issue "certainly.com"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: splashthat.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - adobe
  - apple
  - atlassian
  - facebook
  - globalsign
  - google
  - hubspot
  - microsoft
  - miro
  - postman
  - stripe
  - zendesk
  - zoom
hosts:
- cert_expires: Feb 21 09:08:24 2027 GMT
  host: splashthat.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 19 00:24:52 2027 GMT
  host: api-docs.splashthat.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 27 00:32:41 2027 GMT
  host: api.splashthat.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Splash Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Splash, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Splash
provider_slug: splashthat
slug: splashthat-domain-security
source_filename: splashthat-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: splashthat.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 21 09:08:24 2027 GMT\n  hsts: null\n- host: api-docs.splashthat.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 19 00:24:52 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.splashthat.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 27 00:32:41 2027 GMT\n  hsts: null\ndomains:\n- domain: splashthat.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"pki.goog\"\n  - 0 issuewild \"amazon.com\"\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 iodef \"mailto:security@splashthat.com\"\n  - 0 issue \"amazon.com\"\n  - 0 issue \"certainly.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - adobe\n  - apple\n  - atlassian\n\
  \  - facebook\n  - globalsign\n  - google\n  - hubspot\n  - microsoft\n  - miro\n  - postman\n  - stripe\n  - zendesk\n  - zoom\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/splashthat/security/splashthat-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Event
- Event Marketing
- Event Management
- Guest Registration
- Ticketing
- Check-in
- Analytics
---
