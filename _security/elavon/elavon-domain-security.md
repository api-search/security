---
description: ''
domains:
- bimi: false
  caa:
  - 0 iodef "mailto:domainadmin@usbank.com"
  - 0 issue "entrust.net"
  - 0 issue "visa.com"
  - 0 issuewild ";"
  - 0 issue "digicert.com; account=34598d5fd7c7c32362dbd871f3557ebac0d69f11f52eca62212aa083919dd593"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: elavon.com
  mta_sts: false
  mx: 4
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - adobe
  - apple
  - atlassian
  - cisco
  - docusign
  - google
  - microsoft
  - webex
hosts:
- cert_expires: Feb 15 23:59:59 2027 GMT
  host: www.elavon.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  7 23:59:59 2027 GMT
  host: developer.elavon.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Elavon Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Elavon, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Elavon
provider_slug: elavon
slug: elavon-domain-security
source_filename: elavon-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.elavon.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 15 23:59:59 2027 GMT\n  hsts: false\n- host: developer.elavon.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  7 23:59:59 2027 GMT\n  hsts: false\ndomains:\n- domain: elavon.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 iodef \"mailto:domainadmin@usbank.com\"\n  - 0 issue \"entrust.net\"\n  - 0 issue \"visa.com\"\n  - 0 issuewild \";\"\n  - 0 issue \"digicert.com; account=34598d5fd7c7c32362dbd871f3557ebac0d69f11f52eca62212aa083919dd593\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - adobe\n  - apple\n  - atlassian\n  - cisco\n  - docusign\n  - google\n  - microsoft\n  - webex\n  mx: 4\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n\
  \  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/elavon/security/elavon-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Payments
- Merchant Services
- Fintech
---
