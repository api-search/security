---
description: ''
domains:
- bimi: false
  caa:
  - 128 issue "digicert.com"
  - 128 issuewild "entrust.net"
  - 128 issue "entrust.net"
  - 128 issuewild "sectigo.com"
  - 128 issue "sectigo.com"
  - 128 iodef "mailto:DISTLIST_ITOps_Windows_Server@LennoxInd.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: lennox.com
  mta_sts: true
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: true
  txt_verifications:
  - amazon-ses
  - anthropic
  - apple
  - docusign
  - google
  - postman
- bimi: false
  caa:
  - 128 issue "entrust.net"
  - 128 issuewild "sectigo.com"
  - 128 issue "sectigo.com"
  - 128 issue "digicert.com"
  - 128 iodef "mailto:DISTLIST_ITOps_Windows_Server@LennoxInd.com"
  - 128 issuewild "entrust.net"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: lennoxinternational.com
  mta_sts: false
  mx: 0
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: true
  txt_verifications:
  - google
hosts:
- cert_expires: Apr  9 23:59:59 2027 GMT
  host: www.lennox.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Apr 11 23:59:59 2027 GMT
  host: www.lennoxinternational.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Apr 25 23:59:59 2027 GMT
  host: www.lennoxpros.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Lennox International Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Lennox International, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Lennox International
provider_slug: lennox-international
slug: lennox-international-domain-security
source_filename: lennox-international-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.lennox.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr  9 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: www.lennoxinternational.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 11 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: www.lennoxpros.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Apr 25 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: lennox.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 128 issue \"digicert.com\"\n  - 128 issuewild \"entrust.net\"\n  - 128 issue \"entrust.net\"\n  - 128 issuewild \"sectigo.com\"\n  - 128 issue \"sectigo.com\"\n  - 128 iodef \"mailto:DISTLIST_ITOps_Windows_Server@LennoxInd.com\"\n  spf: true\n  spf_all:\
  \ -all\n  txt_verifications:\n  - amazon-ses\n  - anthropic\n  - apple\n  - docusign\n  - google\n  - postman\n  mx: 1\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: lennoxinternational.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 128 issue \"entrust.net\"\n  - 128 issuewild \"sectigo.com\"\n  - 128 issue \"sectigo.com\"\n  - 128 issue \"digicert.com\"\n  - 128 iodef \"mailto:DISTLIST_ITOps_Windows_Server@LennoxInd.com\"\n  - 128 issuewild \"entrust.net\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/lennox-international/security/lennox-international-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- HVAC
- Smart Home
- Thermostat
- IoT
- Climate Control
- Fortune 1000
---
