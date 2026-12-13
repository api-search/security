---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-04'
    published: false
  dnssec: false
  domain: nasdaqprivatemarket.com
  spf: true
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-04'
    published: false
  dnssec: false
  domain: investorcashmanagement.com
  spf: true
hosts:
- cert_expires: Feb 19 08:27:28 2027 GMT
  host: www.nasdaqprivatemarket.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
- cert_expires: Jan 17 12:26:48 2027 GMT
  host: www.investorcashmanagement.com
  hsts: true
  hsts_max_age: 31556926
  https: true
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Investor Cash Management Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Investor Cash Management, probed live across 2 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Investor Cash Management
provider_slug: investor-cash-management
slug: investor-cash-management-domain-security
source_filename: investor-cash-management-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-04'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.nasdaqprivatemarket.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 19 08:27:28 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: www.investorcashmanagement.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 17 12:26:48 2027 GMT\n  hsts: true\n  hsts_max_age: 31556926\ndomains:\n- domain: nasdaqprivatemarket.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-04'\n    published: false\n- domain: investorcashmanagement.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-04'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/investor-cash-management/security/investor-cash-management-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
---
