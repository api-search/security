---
description: ''
domains:
- bimi: false
  caa:
  - 0 issuewild "Digicert.com"
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "digicert.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "amazon.com"
  - 0 issuewild "amazon.com"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: electrainfo.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
  - postman
hosts:
- cert_expires: Dec 29 23:59:59 2026 GMT
  host: electrainfo.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Gresham Technologies Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Gresham Technologies, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.2); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Gresham Technologies
provider_slug: electrainfo
slug: electrainfo-domain-security
source_filename: electrainfo-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: electrainfo.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Dec 29 23:59:59 2026 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: electrainfo.com\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issuewild \"Digicert.com\"\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"digicert.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"amazon.com\"\n  - 0 issuewild \"amazon.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - microsoft\n  - postman\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/electrainfo/security/electrainfo-domain-security.yml
summary_line: TLSv1.2 · HSTS · DNSSEC · DMARC
tags:
- Enterprise Data Management
- Reconciliation
- Regulatory Reporting
- Data Services
- Financial Services
- ESG Data
- Trading Data
---
