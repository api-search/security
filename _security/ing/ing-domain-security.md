---
description: ''
domains:
- bimi: false
  caa:
  - 0 iodef "mailto:ing.certificate.management@ing.com"
  - 0 issuemail "identrust.com"
  - 0 issuewild "swisssign.com"
  - 0 issuemail "ica.cz"
  - 0 issuemail "swisssign.com"
  - 0 issuevmc "identrust.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: ing.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - adobe
  - apple
  - docusign
  - google
hosts:
- cert_expires: Mar  5 04:59:13 2027 GMT
  host: www.ing.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 17 11:01:04 2027 GMT
  host: developer.ing.com
  hsts: true
  hsts_max_age: 31622400
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: ING Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for ING, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: ING
provider_slug: ing
slug: ing-domain-security
source_filename: ing-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.ing.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  5 04:59:13 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: developer.ing.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Mar 17 11:01:04 2027 GMT\n  hsts: true\n  hsts_max_age: 31622400\ndomains:\n- domain: ing.com\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 iodef \"mailto:ing.certificate.management@ing.com\"\n  - 0 issuemail \"identrust.com\"\n  - 0 issuewild \"swisssign.com\"\n  - 0 issuemail \"ica.cz\"\n  - 0 issuemail \"swisssign.com\"\n  - 0 issuevmc \"identrust.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - adobe\n  - apple\n  - docusign\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy:\
  \ reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/ing/security/ing-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Finance
- Banks
- European Banking
- Open Banking
- PSD2
---
