---
description: ''
domains:
- caa:
  - 0 iodef "mailto:technology@lendingfront.com"
  - 0 issue "amazonaws.com"
  - 0 issue "digicert.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  - 0 issuewild "amazonaws.com"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-05'
    published: false
  dnssec: false
  domain: lendingfront.com
  spf: true
hosts:
- cert_expires: Feb 26 13:01:35 2027 GMT
  host: www.lendingfront.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: LendingFront Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for LendingFront, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: LendingFront
provider_slug: lendingfront
slug: lendingfront-domain-security
source_filename: lendingfront-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-05'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.lendingfront.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 26 13:01:35 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: lendingfront.com\n  dnssec: false\n  caa:\n  - 0 iodef \"mailto:technology@lendingfront.com\"\n  - 0 issue \"amazonaws.com\"\n  - 0 issue \"digicert.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issuewild \"amazonaws.com\"\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-05'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/lendingfront/security/lendingfront-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Fintech
- Embedded Lending
- API Platform
- SMB Solutions
---
