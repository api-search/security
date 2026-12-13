---
description: ''
domains:
- caa:
  - 128 iodef "mailto:CAADNS@citi.com"
  - 128 issue "digicert.com"
  - 128 issue "globalsign.com"
  - 128 issuewild ";"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-08'
    published: false
  dnssec: false
  domain: citigroup.com
  spf: true
- caa:
  - 128 iodef "mailto:CAADNS@citi.com"
  - 128 issue "digicert.com"
  - 128 issue "globalsign.com"
  - 128 issuewild ";"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-08'
    published: false
  dnssec: false
  domain: citi.com
  spf: true
hosts:
- cert_expires: Jan 28 23:59:59 2027 GMT
  host: www.citigroup.com
  hsts: null
  https: true
  tls_version: TLSv1.3
- cert_expires: Apr 28 23:59:59 2027 GMT
  host: partner.citi.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Citigroup Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Citigroup, probed live across 2 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Citigroup
provider_slug: citigroup
slug: citigroup-domain-security
source_filename: citigroup-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-08'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.citigroup.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 28 23:59:59 2027 GMT\n  hsts: null\n- host: partner.citi.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 28 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: citigroup.com\n  dnssec: false\n  caa:\n  - 128 iodef \"mailto:CAADNS@citi.com\"\n  - 128 issue \"digicert.com\"\n  - 128 issue \"globalsign.com\"\n  - 128 issuewild \";\"\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-08'\n    published: false\n- domain: citi.com\n  dnssec: false\n  caa:\n  - 128 iodef \"mailto:CAADNS@citi.com\"\n  - 128 issue \"digicert.com\"\n  - 128 issue \"globalsign.com\"\n  - 128 issuewild \";\"\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-08'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/citigroup/security/citigroup-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Banking
- Financial Services
- United States
- Money Center Bank
- Open Banking
- Open Finance
- Treasury and Trade Solutions
- Citi Connect
- Payments
- Foreign Exchange
- Corporate Banking
- Fortune 100
- Canada
- Schedule II Bank
- Institutional Banking
- Treasury and Trade
---
