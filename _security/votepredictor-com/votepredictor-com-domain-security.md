---
description: ''
domains:
- caa:
  - 0 issue "pki.goog"
  - 0 issue "sectigo.com"
  - 0 issue "letsencrypt.org"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-11-28'
    published: false
  dnssec: false
  domain: votepredictor.com
  spf: false
hosts:
- cert_expires: Feb 10 21:39:13 2027 GMT
  host: votepredictor.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: VotePredictor Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for VotePredictor, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=reject).'
provider_name: VotePredictor
provider_slug: votepredictor-com
slug: votepredictor-com-domain-security
source_filename: votepredictor-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-28'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: votepredictor.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 10 21:39:13 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: votepredictor.com\n  dnssec: false\n  caa:\n  - 0 issue \"pki.goog\"\n  - 0 issue \"sectigo.com\"\n  - 0 issue \"letsencrypt.org\"\n  spf: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-11-28'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/votepredictor-com/security/votepredictor-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Election
- Forecast
- Politics
---
