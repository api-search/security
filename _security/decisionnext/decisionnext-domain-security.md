---
description: ''
domains:
- bimi: true
  caa:
  - 0 issuewild "godaddy.com"
  - 0 iodef "mailto:operations@decisionnext.com"
  - 0 issue "amazon.com"
  - 0 issue "godaddy.com"
  - 0 issue "letsencrypt.org"
  - 0 issuewild "amazon.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: decisionnext.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - slack
hosts:
- cert_expires: Feb 12 23:59:59 2027 GMT
  host: decisionnext.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: DecisionNext Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for DecisionNext, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: DecisionNext
provider_slug: decisionnext
slug: decisionnext-domain-security
source_filename: decisionnext-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: decisionnext.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 12 23:59:59 2027 GMT\n  hsts: false\ndomains:\n- domain: decisionnext.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issuewild \"godaddy.com\"\n  - 0 iodef \"mailto:operations@decisionnext.com\"\n  - 0 issue \"amazon.com\"\n  - 0 issue \"godaddy.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issuewild \"amazon.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - slack\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/decisionnext/security/decisionnext-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Analytics
- Artificial Intelligence
- Machine Learning
- Forecasting
- Commodities
- Agriculture
- Food and Beverage
- Mining and Natural Resources
- Supply Chain
- Procurement
- Pricing
- Risk Management
- Decision Support
- Software-as-a-Service
---
