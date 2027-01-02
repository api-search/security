---
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "sectigo.com"
  - 0 issue "pki.goog"
  - 0 issue "letsencrypt.org"
  - 0 issue "digicert.com"
  - 0 issue "microsoft.com"
  - 0 iodef "mailto:ICT.Licensing@monadel.com.au"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: monadelphous.com.au
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - facebook
  - microsoft
hosts:
- cert_expires: Mar 14 23:59:59 2027 GMT
  host: www.monadelphous.com.au
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Monadelphous Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Monadelphous, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.2); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Monadelphous
provider_slug: monadelphous
slug: monadelphous-domain-security
source_filename: monadelphous-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.monadelphous.com.au\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Mar 14 23:59:59 2027 GMT\n  hsts: false\ndomains:\n- domain: monadelphous.com.au\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"sectigo.com\"\n  - 0 issue \"pki.goog\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"digicert.com\"\n  - 0 issue \"microsoft.com\"\n  - 0 iodef \"mailto:ICT.Licensing@monadel.com.au\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - facebook\n  - microsoft\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/monadelphous/security/monadelphous-domain-security.yml
summary_line: TLSv1.2 · DMARC
tags:
- Company
- Engineering
- Construction
- Maintenance Services
- Industrial Services
- Mining
- Energy
- Infrastructure
- Australia
---
