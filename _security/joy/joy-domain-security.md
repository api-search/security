---
description: ''
domains:
- bimi: false
  caa:
  - 0 issuewild "certainly.com"
  - 0 issuewild "sectigo.com"
  - 0 iodef "mailto:security@withjoy.com"
  - 0 issue "amazon.com"
  - 0 issue "amazonaws.com"
  - 0 issue "amazontrust.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: withjoy.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - atlassian
  - google
  - microsoft
  - openai
hosts:
- cert_expires: May 20 23:04:27 2027 GMT
  host: withjoy.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Joy Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Joy, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Joy
provider_slug: joy
slug: joy-domain-security
source_filename: joy-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: withjoy.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 20 23:04:27 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: withjoy.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issuewild \"certainly.com\"\n  - 0 issuewild \"sectigo.com\"\n  - 0 iodef \"mailto:security@withjoy.com\"\n  - 0 issue \"amazon.com\"\n  - 0 issue \"amazonaws.com\"\n  - 0 issue \"amazontrust.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - google\n  - microsoft\n  - openai\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/joy/security/joy-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Wedding
- Event Planning
- Consumer
- Registry
- RSVP
- Mobile App
- Weddings
---
