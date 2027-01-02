---
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "pki.dfn.de"
  - 0 issue "trust-provider.com"
  - 0 issue "usertrust.com"
  - 0 issue "harica.gr"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: tu.berlin
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - facebook
  - google
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  domain: tu-berlin.de
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - cisco
  - facebook
  - google
hosts:
- cert_expires: Feb 26 23:46:46 2027 GMT
  host: www.tu.berlin
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: May 23 14:38:23 2027 GMT
  host: depositonce.tu-berlin.de
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: May 23 14:47:30 2027 GMT
  host: api-depositonce.tu-berlin.de
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Technical University of Berlin Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Technical University of Berlin, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Technical University of Berlin
provider_slug: tu-berlin
slug: tu-berlin-domain-security
source_filename: tu-berlin-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.tu.berlin\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 26 23:46:46 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: depositonce.tu-berlin.de\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 23 14:38:23 2027 GMT\n  hsts: false\n- host: api-depositonce.tu-berlin.de\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 23 14:47:30 2027 GMT\n  hsts: false\ndomains:\n- domain: tu.berlin\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issue \"pki.dfn.de\"\n  - 0 issue \"trust-provider.com\"\n  - 0 issue \"usertrust.com\"\n  - 0 issue \"harica.gr\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - facebook\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n\
  \  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: tu-berlin.de\n  dnssec: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - cisco\n  - facebook\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/tu-berlin/security/tu-berlin-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- University
- Higher Education
- Education
- Technical University
- Germany
- Berlin
- Research Data
- Open Access
- Repository
- Library
- Identity Federation
- Course Catalog
- Research Computing
---
