---
description: ''
domains:
- caa:
  - 0 issuewild "amazon.com"
  - 0 iodef "\"mailto:reportvuln@bloomberg.net\""
  - 0 issue "\"digicert.com\""
  - 0 issue "\"pki.goog\""
  - 0 issue "\"sectigo.com\""
  - 0 issue "amazon.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-11-25'
    published: false
  dnssec: false
  domain: secondmeasure.com
  spf: true
hosts:
- cert_expires: Feb  9 01:23:42 2027 GMT
  host: secondmeasure.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Second Measure Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Second Measure, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Second Measure
provider_slug: second-measure
slug: second-measure-domain-security
source_filename: second-measure-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-25'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: secondmeasure.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  9 01:23:42 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: secondmeasure.com\n  dnssec: false\n  caa:\n  - 0 issuewild \"amazon.com\"\n  - 0 iodef \"\\\"mailto:reportvuln@bloomberg.net\\\"\"\n  - 0 issue \"\\\"digicert.com\\\"\"\n  - 0 issue \"\\\"pki.goog\\\"\"\n  - 0 issue \"\\\"sectigo.com\\\"\"\n  - 0 issue \"amazon.com\"\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-11-25'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/second-measure/security/second-measure-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Cloud
- Alternative Data
- Analytics
- Consumer Insights
- Financial Data
- Transaction Data
- Bloomberg
---
