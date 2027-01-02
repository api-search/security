---
api_specs:
- filename: odilelabs-com-account-api-openapi.yml
  format: yaml
  label: odilelabs-com Account API
  slug: odilelabs-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/odilelabs-com/openapi/odilelabs-com-account-api-openapi.yml
- filename: odilelabs-com-lines-api-openapi.yml
  format: yaml
  label: odilelabs-com Lines API
  slug: odilelabs-com-lines-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/odilelabs-com/openapi/odilelabs-com-lines-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 iodef "mailto:hello@odilelabs.com"
  - 0 issue "comodoca.com"
  - 0 issue "digicert.com; cansignhttpexchanges=yes"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  - 0 issue "sectigo.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: odilelabs.com
  mta_sts: true
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: true
  txt_verifications:
  - google
  - microsoft
hosts:
- cert_expires: Feb 15 02:58:32 2027 GMT
  host: odilelabs.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb  1 20:13:24 2027 GMT
  host: api.odilelabs.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: odilelabs-com Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for odilelabs-com, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: odilelabs-com
provider_slug: odilelabs-com
slug: odilelabs-com-domain-security
source_filename: odilelabs-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: odilelabs.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 15 02:58:32 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.odilelabs.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  1 20:13:24 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: odilelabs.com\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 iodef \"mailto:hello@odilelabs.com\"\n  - 0 issue \"comodoca.com\"\n  - 0 issue \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issue \"sectigo.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n\
  \  - google\n  - microsoft\n  mx: 3\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/odilelabs-com/security/odilelabs-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Communication Infrastructure
- AI Receptionist
- Phone Answering
- Developer API
---
