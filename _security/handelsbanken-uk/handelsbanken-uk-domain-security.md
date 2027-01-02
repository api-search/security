---
description: ''
domains:
- bimi: true
  caa:
  - 0 issuewild ";"
  - 0 issue "digicert.com"
  - 0 iodef "mailto:sirt@handelsbanken.se"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  domain: handelsbanken.co.uk
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - apple
  - docusign
  - google
  - miro
- bimi: true
  caa:
  - 0 issue "digicert.com"
  - 0 issuewild ";"
  - 0 iodef "mailto:sirt@handelsbanken.se"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: handelsbanken.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - adobe
  - apple
  - google
hosts:
- cert_expires: Apr  3 23:59:59 2027 GMT
  host: www.handelsbanken.co.uk
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 19 23:59:59 2027 GMT
  host: developer.handelsbanken.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: May 23 23:59:59 2027 GMT
  host: api.handelsbanken.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Handelsbanken UK Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Handelsbanken UK, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Handelsbanken UK
provider_slug: handelsbanken-uk
slug: handelsbanken-uk-domain-security
source_filename: handelsbanken-uk-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.handelsbanken.co.uk\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr  3 23:59:59 2027 GMT\n  hsts: null\n- host: developer.handelsbanken.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 19 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.handelsbanken.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 23 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: handelsbanken.co.uk\n  dnssec: true\n  caa:\n  - 0 issuewild \";\"\n  - 0 issue \"digicert.com\"\n  - 0 iodef \"mailto:sirt@handelsbanken.se\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - apple\n  - docusign\n  - google\n  - miro\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n\
  \  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: handelsbanken.com\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issue \"digicert.com\"\n  - 0 issuewild \";\"\n  - 0 iodef \"mailto:sirt@handelsbanken.se\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - adobe\n  - apple\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/handelsbanken-uk/security/handelsbanken-uk-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Banking
- Open Banking
- Financial Services
- PSD2
- Berlin Group
- NextGenPSD2
- Payments
- Account Information
- United Kingdom
- Fintech
---
