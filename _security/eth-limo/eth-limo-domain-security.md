---
description: ''
domains:
- bimi: false
  caa:
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "pki.goog; cansignhttpexchanges=yes"
  - 0 issuewild "sectigo.com"
  - 0 iodef "mailto:caa@eth.limo"
  - 0 issue "amazon.com"
  - 0 issue "letsencrypt.org"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-28'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: eth.limo
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - ahrefs
  - google
hosts:
- cert_expires: Feb 28 08:24:28 2027 GMT
  host: eth.limo
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: DAEMON — on-chain generative art (8004 NONCE + KOINE) Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for DAEMON — on-chain generative art (8004 NONCE + KOINE), probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: DAEMON — on-chain generative art (8004 NONCE + KOINE)
provider_slug: eth-limo
slug: eth-limo-domain-security
source_filename: eth-limo-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-28'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: eth.limo\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 28 08:24:28 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: eth.limo\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issuewild \"sectigo.com\"\n  - 0 iodef \"mailto:caa@eth.limo\"\n  - 0 issue \"amazon.com\"\n  - 0 issue \"letsencrypt.org\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - ahrefs\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-28'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/eth-limo/security/eth-limo-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
---
