---
description: ''
domains:
- bimi: false
  caa:
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "digicert.com"
  - 0 issue "digicert.com"
  - 0 issue "pki.goog"
  - 0 issue "sectigo.com"
  - 0 issuewild "pki.goog"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: levelaccess.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: true
  txt_verifications:
  - adobe
  - amazon-ses
  - anthropic
  - apple
  - atlassian
  - docusign
  - google
  - microsoft
  - miro
hosts:
- cert_expires: Feb 15 09:37:54 2027 GMT
  host: www.levelaccess.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Levelaccess Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Levelaccess, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Levelaccess
provider_slug: levelaccess
slug: levelaccess-domain-security
source_filename: levelaccess-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.levelaccess.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 15 09:37:54 2027 GMT\n  hsts: false\ndomains:\n- domain: levelaccess.com\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"digicert.com\"\n  - 0 issue \"digicert.com\"\n  - 0 issue \"pki.goog\"\n  - 0 issue \"sectigo.com\"\n  - 0 issuewild \"pki.goog\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - adobe\n  - amazon-ses\n  - anthropic\n  - apple\n  - atlassian\n  - docusign\n  - google\n  - microsoft\n  - miro\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/levelaccess/security/levelaccess-domain-security.yml
summary_line: TLSv1.3 · DNSSEC · DMARC
tags:
- Accessibility
- Digital Accessibility
- Compliance
- Testing
- Remediation
- Governance
- Enterprise
---
