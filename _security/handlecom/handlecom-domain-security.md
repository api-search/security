---
description: ''
domains:
- caa:
  - 0 issuewild "pki.goog; cansignhttpexchanges=yes"
  - 0 issue "digicert.com; cansignhttpexchanges=yes"
  - 0 issuewild "ssl.com"
  - 0 issuewild "digicert.com; cansignhttpexchanges=yes"
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  - 0 issue "amazontrust.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-03'
    published: false
  dnssec: true
  domain: handle.com
  spf: true
hosts:
- cert_expires: Jan 15 13:06:00 2027 GMT
  host: www.handle.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Handlecom Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Handlecom, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Handlecom
provider_slug: handlecom
slug: handlecom-domain-security
source_filename: handlecom-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-03'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.handle.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 15 13:06:00 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: handle.com\n  dnssec: true\n  caa:\n  - 0 issuewild \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issue \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issuewild \"ssl.com\"\n  - 0 issuewild \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issue \"amazontrust.com\"\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-03'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/handlecom/security/handlecom-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
---
