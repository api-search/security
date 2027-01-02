---
description: ''
domains:
- bimi: false
  caa:
  - 0 issuewild "quovadisglobal.com"
  - 0 issuewild "swisssign.com"
  - 0 iodef "mailto:pkiadmin@vontobel.com"
  - 0 iodef "mailto:security@vontobel.com"
  - 0 issue "digicert.com"
  - 0 issue "globalsign.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-24'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: vontobel.com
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
  - cisco
  - docusign
  - google
  - microsoft
hosts:
- cert_expires: Apr  1 23:59:59 2027 GMT
  host: www.vontobel.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Vontobel Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Vontobel, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Vontobel
provider_slug: vontobel
slug: vontobel-domain-security
source_filename: vontobel-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.vontobel.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr  1 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: vontobel.com\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issuewild \"quovadisglobal.com\"\n  - 0 issuewild \"swisssign.com\"\n  - 0 iodef \"mailto:pkiadmin@vontobel.com\"\n  - 0 iodef \"mailto:security@vontobel.com\"\n  - 0 issue \"digicert.com\"\n  - 0 issue \"globalsign.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - adobe\n  - apple\n  - atlassian\n  - cisco\n  - docusign\n  - google\n  - microsoft\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/vontobel/security/vontobel-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Financial Services
- Wealth Management
- Asset Management
- Investment
- Switzerland
---
