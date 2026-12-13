---
description: ''
domains:
- caa:
  - 0 issuewild "amazon.com"
  - 0 issuewild "pki.goog"
  - 0 issuewild "digicert.com"
  - 0 issuewild "comodo.com"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-11-29'
    published: false
  dnssec: true
  domain: appsheet.com
  spf: true
hosts:
- cert_expires: Jan 26 08:29:22 2027 GMT
  host: about.appsheet.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Google AppSheet Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Google AppSheet, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Google AppSheet
provider_slug: appsheet
slug: appsheet-domain-security
source_filename: appsheet-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-29'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: about.appsheet.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 26 08:29:22 2027 GMT\n  hsts: false\ndomains:\n- domain: appsheet.com\n  dnssec: true\n  caa:\n  - 0 issuewild \"amazon.com\"\n  - 0 issuewild \"pki.goog\"\n  - 0 issuewild \"digicert.com\"\n  - 0 issuewild \"comodo.com\"\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-11-29'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/appsheet/security/appsheet-domain-security.yml
summary_line: TLSv1.3 · DNSSEC · DMARC
tags:
- Company
---
