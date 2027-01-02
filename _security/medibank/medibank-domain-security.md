---
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "pki.goog;"
  - 0 issuewild "digicert.com"
  - 0 issuewild "pki.goog;"
  - 0 iodef "mailto:mpl_secops_alerts@medibank.com.au"
  - 0 issue "digicert.com"
  - 0 issue "entrust.net"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-21'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: medibank.com.au
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - apple
  - atlassian
  - cisco
  - docusign
  - facebook
  - globalsign
  - google
  - microsoft
  - miro
  - postman
hosts:
- cert_expires: Jun  3 23:59:59 2027 GMT
  host: www.medibank.com.au
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- host: providers.medibank.com.au
  https: false
  https_record:
    present: false
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Medibank Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Medibank, probed live across 2 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Medibank
provider_slug: medibank
slug: medibank-domain-security
source_filename: medibank-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-21'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.medibank.com.au\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun  3 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: providers.medibank.com.au\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: medibank.com.au\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"pki.goog;\"\n  - 0 issuewild \"digicert.com\"\n  - 0 issuewild \"pki.goog;\"\n  - 0 iodef \"mailto:mpl_secops_alerts@medibank.com.au\"\n  - 0 issue \"digicert.com\"\n  - 0 issue \"entrust.net\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - apple\n  - atlassian\n  - cisco\n  - docusign\n  - facebook\n  - globalsign\n  - google\n  - microsoft\n  - miro\n  - postman\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt:\
  \ false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-21'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/medibank/security/medibank-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Insurance
- Australia
- Health Insurance
- Private Health Insurance
- Life and Health
- Carrier
- Claims
- Policy Administration
- Travel Insurance
- Pet Insurance
---
