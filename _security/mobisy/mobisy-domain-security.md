---
description: ''
domains:
- caa:
  - 0 iodef "mailto:infosec@mobisy.com"
  - 0 issue "amazon.com"
  - 0 issue "letsencrypt.org"
  - 0 issuewild "amazon.com"
  - 0 issuewild "letsencrypt.org"
  dmarc: false
  dns_aid:
    checked: '2026-12-16'
    published: false
  dnssec: false
  domain: mobisy.com
  spf: true
hosts:
- cert_expires: Feb 28 01:04:37 2027 GMT
  host: www.mobisy.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Mobisy Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Mobisy, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Mobisy
provider_slug: mobisy
slug: mobisy-domain-security
source_filename: mobisy-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-16'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.mobisy.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 28 01:04:37 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: mobisy.com\n  dnssec: false\n  caa:\n  - 0 iodef \"mailto:infosec@mobisy.com\"\n  - 0 issue \"amazon.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issuewild \"amazon.com\"\n  - 0 issuewild \"letsencrypt.org\"\n  spf: true\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-16'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/mobisy/security/mobisy-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Company
- Data
- Retail
- Analytics
- Software-as-a-Service
---
