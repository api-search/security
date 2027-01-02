---
description: ''
domains:
- bimi: true
  caa:
  - 0 issuewild ";"
  - 0 issue "globalsign.com"
  - 0 issue "digicert.com"
  - 0 iodef "mailto:report-abuse@globalsign.com"
  - 0 issue "pki.goog"
  - 0 issue "d-trust.net"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: bnpparibas.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - adobe
  - anthropic
  - atlassian
  - cisco
  - docusign
  - globalsign
  - google
  - microsoft
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: apistore.bnpparibas
  mta_sts: false
  mx: 0
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Mar 27 23:59:59 2027 GMT
  host: www.bnpparibas.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jun 13 23:59:59 2027 GMT
  host: developers.cib.bnpparibas.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jun 20 23:59:59 2027 GMT
  host: apistore.bnpparibas
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: BNP Paribas Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for BNP Paribas, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: BNP Paribas
provider_slug: bnp-paribas
slug: bnp-paribas-domain-security
source_filename: bnp-paribas-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.bnpparibas.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 27 23:59:59 2027 GMT\n  hsts: null\n- host: developers.cib.bnpparibas.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 13 23:59:59 2027 GMT\n  hsts: false\n- host: apistore.bnpparibas\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 20 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: bnpparibas.com\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issuewild \";\"\n  - 0 issue \"globalsign.com\"\n  - 0 issue \"digicert.com\"\n  - 0 iodef \"mailto:report-abuse@globalsign.com\"\n  - 0 issue \"pki.goog\"\n  - 0 issue \"d-trust.net\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - adobe\n  - anthropic\n \
  \ - atlassian\n  - cisco\n  - docusign\n  - globalsign\n  - google\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: apistore.bnpparibas\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/bnp-paribas/security/bnp-paribas-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Banking
- Finance
- Payments
- Capital Markets
- Open Banking
---
