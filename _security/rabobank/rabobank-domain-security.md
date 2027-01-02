---
description: ''
domains:
- bimi: true
  caa:
  - 0 issue "digicert.com"
  - 0 issue "sectigo.com"
  - 0 iodef "mailto:Certificate.Operations@rabobank.com"
  - 0 issue "quovadisglobal.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-19'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: rabobank.com
  mta_sts: true
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: true
  txt_verifications:
  - adobe
  - amazon-ses
  - apple
  - atlassian
  - docusign
  - google
  - microsoft
  - miro
- bimi: true
  caa:
  - 0 iodef "mailto:Certificate.Operations@rabobank.com"
  - 0 issue "amazon.com"
  - 0 issue "sectigo.com"
  - 0 issue "quovadisglobal.com"
  - 0 issue "digicert.com"
  - 0 issue "sidn.nl"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-19'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: rabobank.nl
  mta_sts: true
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: true
  txt_verifications:
  - adobe
  - amazon-ses
  - apple
  - atlassian
  - docusign
  - facebook
  - google
  - microsoft
  - miro
hosts:
- cert_expires: Feb 20 23:59:59 2027 GMT
  host: www.rabobank.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jun 25 23:59:59 2027 GMT
  host: docs.developer.rabobank.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jun 24 23:59:59 2027 GMT
  host: api.rabobank.nl
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Rabobank Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Rabobank, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Rabobank
provider_slug: rabobank
slug: rabobank-domain-security
source_filename: rabobank-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-19'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.rabobank.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 20 23:59:59 2027 GMT\n  hsts: null\n- host: docs.developer.rabobank.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 25 23:59:59 2027 GMT\n  hsts: null\n- host: api.rabobank.nl\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 24 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: rabobank.com\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issue \"digicert.com\"\n  - 0 issue \"sectigo.com\"\n  - 0 iodef \"mailto:Certificate.Operations@rabobank.com\"\n  - 0 issue \"quovadisglobal.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - adobe\n  - amazon-ses\n  - apple\n  - atlassian\n  - docusign\n  - google\n  - microsoft\n  - miro\n\
  \  mx: 1\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-19'\n    published: false\n- domain: rabobank.nl\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 iodef \"mailto:Certificate.Operations@rabobank.com\"\n  - 0 issue \"amazon.com\"\n  - 0 issue \"sectigo.com\"\n  - 0 issue \"quovadisglobal.com\"\n  - 0 issue \"digicert.com\"\n  - 0 issue \"sidn.nl\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - adobe\n  - amazon-ses\n  - apple\n  - atlassian\n  - docusign\n  - facebook\n  - google\n  - microsoft\n  - miro\n  mx: 1\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-19'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/rabobank/security/rabobank-domain-security.yml
summary_line: TLSv1.3 · DNSSEC · DMARC
tags:
- Finance
- Banks
- Banking
- Open Banking
- PSD2
- Berlin Group
- Agriculture
- Cooperative
- European Banking
- Netherlands
---
