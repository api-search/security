---
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: dfinsolutions.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - adobe
  - atlassian
  - docusign
  - google
  - microsoft
  - zendesk
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: dfsco.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - adobe
  - google
hosts:
- cert_expires: Jun 30 23:59:59 2027 GMT
  host: www.dfinsolutions.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- host: developer.dfsco.com
  https: false
  https_record:
    present: false
- host: api.dfsco.com
  https: false
  https_record:
    present: false
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Donnelley Financial Solutions Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Donnelley Financial Solutions, probed live across 3 host(s) and 2 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Donnelley Financial Solutions
provider_slug: donnelley-financial-solutions
slug: donnelley-financial-solutions-domain-security
source_filename: donnelley-financial-solutions-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.dfinsolutions.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 30 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: developer.dfsco.com\n  https_record:\n    present: false\n  https: false\n- host: api.dfsco.com\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: dfinsolutions.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - adobe\n  - atlassian\n  - docusign\n  - google\n  - microsoft\n  - zendesk\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: dfsco.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n\
  \  - adobe\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/donnelley-financial-solutions/security/donnelley-financial-solutions-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Finance
- Regulatory Compliance
- Software
- Enterprise
- Risk Management
- Data Services
---
