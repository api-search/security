---
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "godaddy.com"
  - 0 issue "SECTIGO.COM"
  - 0 issuewild "godaddy.com"
  - 0 issue "ssl.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "digicert.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-20'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: kratosdefense.com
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
  - google
  - microsoft
  - miro
hosts:
- cert_expires: Feb 22 21:31:48 2027 GMT
  host: www.kratosdefense.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- host: developer.kratosdefense.com
  https: false
  https_record:
    present: false
- host: api.kratosdefense.com
  https: false
  https_record:
    present: false
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Kratos Defense & Security Solutions Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Kratos Defense & Security Solutions, probed live across 3 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Kratos Defense & Security Solutions
provider_slug: kratos-defense-and-security-solutions
slug: kratos-defense-and-security-solutions-domain-security
source_filename: kratos-defense-and-security-solutions-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-20'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.kratosdefense.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 22 21:31:48 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: developer.kratosdefense.com\n  https_record:\n    present: false\n  https: false\n- host: api.kratosdefense.com\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: kratosdefense.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"godaddy.com\"\n  - 0 issue \"SECTIGO.COM\"\n  - 0 issuewild \"godaddy.com\"\n  - 0 issue \"ssl.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"digicert.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - apple\n  - atlassian\n  - cisco\n  - google\n  - microsoft\n  - miro\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n\
  \  dns_aid:\n    checked: '2026-12-20'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/kratos-defense-and-security-solutions/security/kratos-defense-and-security-solutions-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Defense
- Security
- Unmanned Systems
- Aerospace
- Missile
- Cyber
---
