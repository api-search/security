---
description: ''
domains:
- caa:
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "pki.goog; cansignhttpexchanges=yes"
  - 0 issuewild "ssl.com"
  - 0 issue "comodoca.com"
  - 0 issue "digicert.com; cansignhttpexchanges=yes"
  - 0 issue "letsencrypt.org"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-05'
    published: false
  dnssec: false
  domain: insuranceagentsdata.com
  spf: false
hosts:
- cert_expires: Jan 27 15:34:29 2027 GMT
  host: insuranceagentsdata.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Insurance Agents Data Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Insurance Agents Data, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=reject).'
provider_name: Insurance Agents Data
provider_slug: insuranceagentsdata-com
slug: insuranceagentsdata-com-domain-security
source_filename: insuranceagentsdata-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-05'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: insuranceagentsdata.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 27 15:34:29 2027 GMT\n  hsts: false\ndomains:\n- domain: insuranceagentsdata.com\n  dnssec: false\n  caa:\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issuewild \"ssl.com\"\n  - 0 issue \"comodoca.com\"\n  - 0 issue \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issue \"letsencrypt.org\"\n  spf: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-05'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/insuranceagentsdata-com/security/insuranceagentsdata-com-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Insurance
- Data
- Contact Lists
- US
---
