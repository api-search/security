---
description: ''
domains:
- caa:
  - 0 issue "amazon.com"
  - 128 issuewild "identrust.com"
  - 0 issue "digicert.com"
  - 0 issue "ssl.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "identrust.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-11-25'
    published: false
  dnssec: false
  domain: cisco.com
  spf: true
hosts:
- cert_expires: May 20 20:22:31 2027 GMT
  host: www.cisco.com
  hsts: null
  https: true
  tls_version: TLSv1.3
- cert_expires: May 22 03:13:44 2027 GMT
  host: developer.cisco.com
  hsts: true
  hsts_max_age: 15552000
  https: true
  tls_version: TLSv1.3
- cert_expires: May 20 01:00:23 2027 GMT
  host: apix.cisco.com
  hsts: null
  https: true
  tls_version: TLSv1.2
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Cisco Support APIs Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Cisco Support APIs, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Cisco Support APIs
provider_slug: cisco-support-apis
slug: cisco-support-apis-domain-security
source_filename: cisco-support-apis-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-25'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.cisco.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 20 20:22:31 2027 GMT\n  hsts: null\n- host: developer.cisco.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 22 03:13:44 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\n- host: apix.cisco.com\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: May 20 01:00:23 2027 GMT\n  hsts: null\ndomains:\n- domain: cisco.com\n  dnssec: false\n  caa:\n  - 0 issue \"amazon.com\"\n  - 128 issuewild \"identrust.com\"\n  - 0 issue \"digicert.com\"\n  - 0 issue \"ssl.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"identrust.com\"\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-11-25'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/cisco-support-apis/security/cisco-support-apis-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Support
- Lifecycle
- Asset Management
- Entitlements
- Enterprise
- Networking
- End of Life
- Defects
- Case Management
- Software Distribution
- RMA
- Smart Net Total Care
---
