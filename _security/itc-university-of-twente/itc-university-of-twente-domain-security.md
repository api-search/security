---
description: ''
domains:
- bimi: false
  caa:
  - 0 issuemail ";"
  - 0 iodef "mailto:scs-ra@utwente.nl"
  - 0 issuewild "letsencrypt.org"
  - 0 issue "letsencrypt.org"
  - 0 issue "harica.gr"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: itc.nl
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - microsoft
hosts:
- cert_expires: Feb  3 06:34:24 2027 GMT
  host: www.itc.nl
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
name: ITC, University of Twente Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for ITC, University of Twente, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: ITC, University of Twente
provider_slug: itc-university-of-twente
slug: itc-university-of-twente-domain-security
source_filename: itc-university-of-twente-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.itc.nl\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  3 06:34:24 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: itc.nl\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issuemail \";\"\n  - 0 iodef \"mailto:scs-ra@utwente.nl\"\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"harica.gr\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/itc-university-of-twente/security/itc-university-of-twente-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Research
- Education
- ICT
- Innovation
---
