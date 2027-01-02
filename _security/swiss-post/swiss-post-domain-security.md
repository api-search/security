---
api_specs:
- filename: swiss-post-openapi-generated.yml
  format: yaml
  label: Swiss Post API
  slug: swiss-post-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/swiss-post/openapi/_ae-authored/swiss-post-openapi-generated.yml
description: ''
domains:
- bimi: true
  caa:
  - 0 issue "swisssign.com"
  - 0 iodef "mailto:dns-caa-admin@post.ch"
  - 0 issue "amazon.com"
  - 0 issue "sectigo.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: post.ch
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - atlassian
  - google
  - miro
hosts:
- cert_expires: May  2 08:22:36 2027 GMT
  host: post.ch
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: May  2 07:50:38 2027 GMT
  host: developer.post.ch
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Apr 15 09:59:11 2027 GMT
  host: api.post.ch
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Swiss Post Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Swiss Post, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Swiss Post
provider_slug: swiss-post
slug: swiss-post-domain-security
source_filename: swiss-post-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: post.ch\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May  2 08:22:36 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: developer.post.ch\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May  2 07:50:38 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.post.ch\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 15 09:59:11 2027 GMT\n  hsts: null\ndomains:\n- domain: post.ch\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issue \"swisssign.com\"\n  - 0 iodef \"mailto:dns-caa-admin@post.ch\"\n  - 0 issue \"amazon.com\"\n  - 0 issue \"sectigo.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n\
  \  - google\n  - miro\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/swiss-post/security/swiss-post-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Postal Service
- Logistics
- Finance
- Digital Services
- Switzerland
---
