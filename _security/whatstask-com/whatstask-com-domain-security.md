---
api_specs:
- filename: whatstask-com-openapi-generated.yml
  format: yaml
  label: WhatsTask API
  slug: whatstask-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/whatstask-com/openapi/_ae-authored/whatstask-com-openapi-generated.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issuewild "comodoca.com"
  - 0 issuewild "digicert.com; cansignhttpexchanges=yes"
  - 0 issuewild "globalsign.com"
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "pki.goog; cansignhttpexchanges=yes"
  - 0 issuewild "sectigo.com"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: whatstask.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  6 16:54:42 2027 GMT
  host: whatstask.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  1 00:54:38 2027 GMT
  host: www.whatstask.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 25 06:03:07 2027 GMT
  host: pm.whatstask.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: WhatsTask Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for WhatsTask, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: WhatsTask
provider_slug: whatstask-com
slug: whatstask-com-domain-security
source_filename: whatstask-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: whatstask.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  6 16:54:42 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: www.whatstask.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  1 00:54:38 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: pm.whatstask.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 25 06:03:07 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: whatstask.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issuewild \"comodoca.com\"\n  - 0 issuewild \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issuewild \"globalsign.com\"\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issuewild \"\
  sectigo.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/whatstask-com/security/whatstask-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Project Management
- AI Agents
- Collaboration
- Automation
- Freelancers
---
