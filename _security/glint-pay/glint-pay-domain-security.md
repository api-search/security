---
description: ''
domains:
- caa:
  - 0 iodef "mailto:infrastructure@glintpay.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  - 0 issuewild "amazon.com"
  - 0 issuewild "amazonaws.com"
  - 0 issuewild "amazontrust.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-02'
    published: false
  dnssec: true
  domain: glintpay.com
  spf: true
hosts:
- cert_expires: Feb 16 09:19:09 2027 GMT
  host: glintpay.com
  hsts: true
  hsts_max_age: 15552000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Glint Pay Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Glint Pay, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Glint Pay
provider_slug: glint-pay
slug: glint-pay-domain-security
source_filename: glint-pay-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-02'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: glintpay.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 16 09:19:09 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\ndomains:\n- domain: glintpay.com\n  dnssec: true\n  caa:\n  - 0 iodef \"mailto:infrastructure@glintpay.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issuewild \"amazon.com\"\n  - 0 issuewild \"amazonaws.com\"\n  - 0 issuewild \"amazontrust.com\"\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-02'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/glint-pay/security/glint-pay-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Payments
- Gold
- Silver
- Mastercard
- Electronic Money
- Asset‑backed Savings
---
