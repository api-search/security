---
description: ''
domains:
- caa:
  - 0 issuewild "pki.goog"
  - 0 issuewild "digicert.com"
  - 0 issuewild "letsencrypt.org"
  - 0 issue "sectigo.com"
  - 0 issue "amazon.com"
  - 0 issue "letsencrypt.org"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-05'
    published: false
  dnssec: true
  domain: levelaccess.com
  spf: true
hosts:
- cert_expires: Jan 14 11:45:57 2027 GMT
  host: www.levelaccess.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Levelaccess Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Levelaccess, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Levelaccess
provider_slug: levelaccess
slug: levelaccess-domain-security
source_filename: levelaccess-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-05'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.levelaccess.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 14 11:45:57 2027 GMT\n  hsts: false\ndomains:\n- domain: levelaccess.com\n  dnssec: true\n  caa:\n  - 0 issuewild \"pki.goog\"\n  - 0 issuewild \"digicert.com\"\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issue \"sectigo.com\"\n  - 0 issue \"amazon.com\"\n  - 0 issue \"letsencrypt.org\"\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-05'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/levelaccess/security/levelaccess-domain-security.yml
summary_line: TLSv1.3 · DNSSEC · DMARC
tags:
- Accessibility
- Digital Accessibility
- Compliance
- Testing
- Remediation
- Governance
- Enterprise
---
