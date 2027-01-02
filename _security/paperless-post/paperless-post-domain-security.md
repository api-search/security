---
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: paperlesspost.com
  mta_sts: true
  mx: 7
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: true
  txt_verifications:
  - anthropic
  - globalsign
  - google
  - microsoft
hosts:
- cert_expires: Feb 20 12:48:34 2027 GMT
  host: www.paperlesspost.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 27 21:11:46 2027 GMT
  host: partyshop.paperlesspost.com
  hsts: true
  hsts_max_age: 7889238
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Paperless Post Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Paperless Post, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Paperless Post
provider_slug: paperless-post
slug: paperless-post-domain-security
source_filename: paperless-post-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.paperlesspost.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 20 12:48:34 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: partyshop.paperlesspost.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 27 21:11:46 2027 GMT\n  hsts: true\n  hsts_max_age: 7889238\ndomains:\n- domain: paperlesspost.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - globalsign\n  - google\n  - microsoft\n  mx: 7\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/paperless-post/security/paperless-post-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Invitations
- Event
- Greeting Cards
- Stationery
- Consumer
- E-Commerce
- RSVP
- Design
---
