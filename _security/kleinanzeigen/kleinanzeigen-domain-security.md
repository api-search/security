---
api_specs:
- filename: kleinanzeigen-openapi-generated.yml
  format: yaml
  label: Kleinanzeigen API
  slug: kleinanzeigen-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kleinanzeigen/openapi/_ae-authored/kleinanzeigen-openapi-generated.yml
description: ''
domains:
- bimi: true
  caa:
  - 0 issue "digicert.com"
  - 0 issue "sectigo.com"
  - 0 issue "comodoca.com"
  - 0 iodef "mailto:kleinanzeigen-sre@adevinta.com"
  - 0 issue "amazonaws.com"
  - 0 issue "letsencrypt.org"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: kleinanzeigen.de
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - adobe
  - anthropic
  - docusign
  - google
  - microsoft
  - miro
  - openai
  - slack
hosts:
- cert_expires: May 20 23:59:59 2027 GMT
  host: kleinanzeigen.de
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: May 20 23:59:59 2027 GMT
  host: developer.kleinanzeigen.de
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Kleinanzeigen Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Kleinanzeigen, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Kleinanzeigen
provider_slug: kleinanzeigen
slug: kleinanzeigen-domain-security
source_filename: kleinanzeigen-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: kleinanzeigen.de\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 20 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: developer.kleinanzeigen.de\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 20 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: kleinanzeigen.de\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"digicert.com\"\n  - 0 issue \"sectigo.com\"\n  - 0 issue \"comodoca.com\"\n  - 0 iodef \"mailto:kleinanzeigen-sre@adevinta.com\"\n  - 0 issue \"amazonaws.com\"\n  - 0 issue \"letsencrypt.org\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - adobe\n  - anthropic\n  - docusign\n  - google\n  - microsoft\n  - miro\n  - openai\n  - slack\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n\
  \  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/kleinanzeigen/security/kleinanzeigen-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Classifieds
- Marketplace
- Germany
- Free Ads
- Consumer
---
