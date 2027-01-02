---
description: ''
domains:
- bimi: true
  caa:
  - 0 issue "pki.goog"
  - 0 issuewild "godaddy.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "entrust.com"
  - 0 issuewild "entrust.net"
  - 0 issuewild "sectigo.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: servus.ca
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - apple
  - cisco
  - docusign
  - facebook
  - google
  - miro
hosts:
- cert_expires: Jan 20 16:21:46 2027 GMT
  host: www.servus.ca
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Servus Credit Union Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Servus Credit Union, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Servus Credit Union
provider_slug: servus-credit-union
slug: servus-credit-union-domain-security
source_filename: servus-credit-union-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.servus.ca\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 20 16:21:46 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: servus.ca\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issue \"pki.goog\"\n  - 0 issuewild \"godaddy.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"entrust.com\"\n  - 0 issuewild \"entrust.net\"\n  - 0 issuewild \"sectigo.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - apple\n  - cisco\n  - docusign\n  - facebook\n  - google\n  - miro\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/servus-credit-union/security/servus-credit-union-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Financial Services
- Banking
- Canada
- Credit Union
- Cooperative
- Alberta
- Open Banking
---
