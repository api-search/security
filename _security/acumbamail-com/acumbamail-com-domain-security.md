---
description: ''
domains:
- bimi: true
  caa:
  - 0 issuewild "letsencrypt.org"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-30'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: acumbamail.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - ahrefs
  - apple
  - atlassian
  - google
  - microsoft
hosts:
- cert_expires: Mar  8 00:21:11 2027 GMT
  host: acumbamail.com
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
name: Acumbamail Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Acumbamail, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Acumbamail
provider_slug: acumbamail-com
slug: acumbamail-com-domain-security
source_filename: acumbamail-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-30'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: acumbamail.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  8 00:21:11 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: acumbamail.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issuewild \"letsencrypt.org\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - ahrefs\n  - apple\n  - atlassian\n  - google\n  - microsoft\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-30'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/acumbamail-com/security/acumbamail-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- email marketing
- sms marketing
- whatsapp
- landing pages
- marketing automation
- Email
- Transactional Email
- MCP
---
