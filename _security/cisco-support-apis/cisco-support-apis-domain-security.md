---
description: ''
domains:
- bimi: true
  caa:
  - 0 issue "amazon.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "identrust.com"
  - 0 issue "ssl.com"
  - 0 issue "pki.goog"
  - 128 iodef "mailto:infosec@cisco.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: cisco.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: none
  tls_rpt: false
  txt_verifications:
  - adobe
  - amazon-ses
  - anthropic
  - apple
  - atlassian
  - docusign
  - facebook
  - google
  - microsoft
  - miro
  - notion
  - postman
  - stripe
  - twilio
hosts:
- cert_expires: May 22 03:13:44 2027 GMT
  host: developer.cisco.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: May 20 01:00:23 2027 GMT
  host: apix.cisco.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Cisco Support APIs Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Cisco Support APIs, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Cisco Support APIs
provider_slug: cisco-support-apis
slug: cisco-support-apis-domain-security
source_filename: cisco-support-apis-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: developer.cisco.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 22 03:13:44 2027 GMT\n  hsts: null\n- host: apix.cisco.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: May 20 01:00:23 2027 GMT\n  hsts: null\ndomains:\n- domain: cisco.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"amazon.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"identrust.com\"\n  - 0 issue \"ssl.com\"\n  - 0 issue \"pki.goog\"\n  - 128 iodef \"mailto:infosec@cisco.com\"\n  spf: true\n  spf_all: none\n  txt_verifications:\n  - adobe\n  - amazon-ses\n  - anthropic\n  - apple\n  - atlassian\n  - docusign\n  - facebook\n  - google\n  - microsoft\n  - miro\n  - notion\n  - postman\n  - stripe\n  - twilio\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt:\
  \ false\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/cisco-support-apis/security/cisco-support-apis-domain-security.yml
summary_line: TLSv1.3 · DMARC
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
