---
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: ens-lyon.fr
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - atlassian
  - google
  - microsoft
- bimi: false
  caa:
  - 0 iodef "mailto:tcs@renater.fr"
  - 0 issuewild "harica.gr"
  - 0 issue "harica.gr"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: renater.fr
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: true
  txt_verifications:
  - google
hosts:
- cert_expires: Apr 20 23:04:00 2027 GMT
  host: www.ens-lyon.fr
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Apr 17 07:41:15 2027 GMT
  host: services.renater.fr
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  5 11:40:23 2027 GMT
  host: idp.ens-lyon.fr
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: École Normale Supérieure de Lyon Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for École Normale Supérieure de Lyon, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: École Normale Supérieure de Lyon
provider_slug: ens-lyon
slug: ens-lyon-domain-security
source_filename: ens-lyon-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.ens-lyon.fr\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 20 23:04:00 2027 GMT\n  hsts: null\n- host: services.renater.fr\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 17 07:41:15 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: idp.ens-lyon.fr\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Feb  5 11:40:23 2027 GMT\n  hsts: null\ndomains:\n- domain: ens-lyon.fr\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - atlassian\n  - google\n  - microsoft\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: renater.fr\n\
  \  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 iodef \"mailto:tcs@renater.fr\"\n  - 0 issuewild \"harica.gr\"\n  - 0 issue \"harica.gr\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/ens-lyon/security/ens-lyon-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- University
- Higher Education
- Education
- France
- Grande École
- Identity Federation
- Shibboleth
- SAML
- Research Repository
- Open Access
- OAI-PMH
- Research Computing
---
