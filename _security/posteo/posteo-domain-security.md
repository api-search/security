---
description: ''
domains:
- bimi: false
  caa:
  - 0 iodef "mailto:hostmaster@posteo.de"
  - 0 issuewild "geotrust.com"
  - 0 issuewild "d-trust.net"
  - 0 issue "geotrust.com"
  - 0 issue "d-trust.net"
  - 0 issue "certum.pl"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: posteo.de
  mta_sts: true
  mx: 4
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: true
  txt_verifications: []
hosts:
- cert_expires: Feb 24 23:59:59 2027 GMT
  host: posteo.de
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    ech: false
    present: true
    priority: 1
    target: lbr03.posteo.de.
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Posteo Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Posteo, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: Posteo
provider_slug: posteo
slug: posteo-domain-security
source_filename: posteo-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: posteo.de\n  https_record:\n    present: true\n    priority: 1\n    target: lbr03.posteo.de.\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 24 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: posteo.de\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 iodef \"mailto:hostmaster@posteo.de\"\n  - 0 issuewild \"geotrust.com\"\n  - 0 issuewild \"d-trust.net\"\n  - 0 issue \"geotrust.com\"\n  - 0 issue \"d-trust.net\"\n  - 0 issue \"certum.pl\"\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 4\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/posteo/security/posteo-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Email
- Privacy
- Security
- Sustainability
- German
---
