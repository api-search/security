---
description: ''
domains:
- bimi: false
  caa:
  - 128 issue "swisssign.com"
  - 128 issue "thawte.com"
  - 128 issue "digicert.com"
  - 128 issue "letsencrypt.org"
  - 128 issuewild ";"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-21'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: efginternational.com
  mta_sts: false
  mx: 4
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - apple
  - google
  - microsoft
hosts:
- cert_expires: Jan  6 23:59:59 2027 GMT
  host: www.efginternational.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Efginternational Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Efginternational, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Efginternational
provider_slug: efginternational
slug: efginternational-domain-security
source_filename: efginternational-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-21'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.efginternational.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan  6 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: efginternational.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 128 issue \"swisssign.com\"\n  - 128 issue \"thawte.com\"\n  - 128 issue \"digicert.com\"\n  - 128 issue \"letsencrypt.org\"\n  - 128 issuewild \";\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - apple\n  - google\n  - microsoft\n  mx: 4\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-21'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/efginternational/security/efginternational-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Data
- Integration
- Technology
- Private Banking
- Asset Management
- Wealth Services
- Investment Solutions
- Institutional Clients
- Financial Services
---
