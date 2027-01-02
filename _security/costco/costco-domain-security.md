---
description: ''
domains:
- bimi: false
  caa:
  - 128 issue "digicert.com"
  - 128 issue "certainly.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: costco.com
  mta_sts: false
  mx: 4
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - adobe
  - atlassian
  - docusign
  - facebook
  - google
  - microsoft
  - postman
hosts:
- cert_expires: Jan 10 17:12:13 2027 GMT
  host: www.costco.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Costco Wholesale Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Costco Wholesale, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Costco Wholesale
provider_slug: costco
slug: costco-domain-security
source_filename: costco-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.costco.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 10 17:12:13 2027 GMT\n  hsts: null\ndomains:\n- domain: costco.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 128 issue \"digicert.com\"\n  - 128 issue \"certainly.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - adobe\n  - atlassian\n  - docusign\n  - facebook\n  - google\n  - microsoft\n  - postman\n  mx: 4\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/costco/security/costco-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- B2B
- Big-Box
- E-Commerce
- EDI
- Fortune 500
- Grocery
- Membership
- Pharmacy
- Retail
- Supplier Portal
- Travel
- Warehouse Club
- Wholesale
---
