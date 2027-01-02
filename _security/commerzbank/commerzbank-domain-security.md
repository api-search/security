---
description: ''
domains:
- bimi: true
  caa:
  - 0 issue "digicert.com"
  - 0 iodef "mailto:caa-alerts@commerzbank.com"
  - 0 issue "globalsign.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: commerzbank.de
  mta_sts: true
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: true
  txt_verifications:
  - apple
  - facebook
  - google
hosts:
- cert_expires: Mar 26 10:16:29 2027 GMT
  host: www.commerzbank.de
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Commerzbank Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Commerzbank, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Commerzbank
provider_slug: commerzbank
slug: commerzbank-domain-security
source_filename: commerzbank-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.commerzbank.de\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 26 10:16:29 2027 GMT\n  hsts: null\ndomains:\n- domain: commerzbank.de\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"digicert.com\"\n  - 0 iodef \"mailto:caa-alerts@commerzbank.com\"\n  - 0 issue \"globalsign.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - apple\n  - facebook\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/commerzbank/security/commerzbank-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Banking
- Finance
- Open Banking
- Germany
---
