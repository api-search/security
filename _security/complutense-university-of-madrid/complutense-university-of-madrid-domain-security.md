---
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "harica.gr"
  - 0 issuewild "harica.gr"
  - 0 iodef "mailto:admin@ucm.es"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: ucm.es
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
- bimi: false
  caa:
  - 0 iodef "mailto:caa@rediris.es"
  - 0 issue "accv.es"
  - 0 issue "fnmt.es"
  - 0 issue "letsencrypt.org"
  - 0 issue "harica.gr"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: rediris.es
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jun 14 08:56:33 2027 GMT
  host: www.ucm.es
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- host: docta.ucm.es
  https: false
  https_record:
    present: false
- cert_expires: Mar  5 12:23:46 2027 GMT
  host: www.rediris.es
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Complutense University of Madrid Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Complutense University of Madrid, probed live across 3 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Complutense University of Madrid
provider_slug: complutense-university-of-madrid
slug: complutense-university-of-madrid-domain-security
source_filename: complutense-university-of-madrid-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.ucm.es\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 14 08:56:33 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docta.ucm.es\n  https_record:\n    present: false\n  https: false\n- host: www.rediris.es\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  5 12:23:46 2027 GMT\n  hsts: false\ndomains:\n- domain: ucm.es\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"harica.gr\"\n  - 0 issuewild \"harica.gr\"\n  - 0 iodef \"mailto:admin@ucm.es\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: rediris.es\n  dnssec: true\n  dnssec_validated:\
  \ true\n  caa:\n  - 0 iodef \"mailto:caa@rediris.es\"\n  - 0 issue \"accv.es\"\n  - 0 issue \"fnmt.es\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"harica.gr\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/complutense-university-of-madrid/security/complutense-university-of-madrid-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- University
- Higher Education
- Education
- Public Research University
- Spain
- Madrid
- Open Data
- Research Data
- Institutional Repository
- Identity Federation
- OAI-PMH
- DSpace
- DKAN
---
