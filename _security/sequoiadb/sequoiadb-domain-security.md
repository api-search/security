---
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: sequoiadb.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - globalsign
  - google
hosts:
- cert_expires: Jan 18 07:38:12 2027 GMT
  host: www.sequoiadb.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: SequoiaDB Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for SequoiaDB, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.2); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: SequoiaDB
provider_slug: sequoiadb
slug: sequoiadb-domain-security
source_filename: sequoiadb-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.sequoiadb.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Jan 18 07:38:12 2027 GMT\n  hsts: false\ndomains:\n- domain: sequoiadb.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - globalsign\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/sequoiadb/security/sequoiadb-domain-security.yml
summary_line: TLSv1.2
tags:
- Company
- Enterprise
- Database
- NoSQL
- Distributed Database
- Document Database
- Financial Services
- Open Source
- Vector Search
---
