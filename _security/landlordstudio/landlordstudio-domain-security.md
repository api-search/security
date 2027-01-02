---
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "godaddy.com"
  - 0 issuewild "godaddy.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "amazon.com"
  - 0 iodef "mailto:security@landlordstudio.com"
  - 0 issue "digicert.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: landlordstudio.com
  mta_sts: true
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: true
  txt_verifications:
  - ahrefs
  - apple
  - facebook
  - google
  - microsoft
  - stripe
hosts:
- cert_expires: Jan 29 04:48:47 2027 GMT
  host: landlordstudio.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 27 13:19:19 2027 GMT
  host: www.landlordstudio.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Apr 12 23:59:59 2027 GMT
  host: portal.landlordstudio.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Landlord Studio Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Landlord Studio, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Landlord Studio
provider_slug: landlordstudio
slug: landlordstudio-domain-security
source_filename: landlordstudio-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: landlordstudio.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 29 04:48:47 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: www.landlordstudio.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 27 13:19:19 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: portal.landlordstudio.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 12 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: landlordstudio.com\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issue \"godaddy.com\"\n  - 0 issuewild \"godaddy.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"amazon.com\"\n  - 0 iodef \"mailto:security@landlordstudio.com\"\
  \n  - 0 issue \"digicert.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - ahrefs\n  - apple\n  - facebook\n  - google\n  - microsoft\n  - stripe\n  mx: 5\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/landlordstudio/security/landlordstudio-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Property Management
- Real Estate
- Rental Income
- Expense Tracking
- Tenant Screening
- Rent Collection
- Financial Reporting
- Accounting
- Making Tax Digital
- MTD
---
