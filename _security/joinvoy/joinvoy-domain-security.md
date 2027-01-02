---
description: ''
domains:
- caa:
  - 0 issue "amazon.com"
  - 0 issue "amazonaws.com"
  - 0 issue "amazontrust.com"
  - 0 issue "awstrust.com"
  - 0 issue "certainly.com"
  - 0 issue "digicert.com"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-14'
    published: false
  dnssec: false
  domain: joinvoy.com
  spf: true
hosts:
- cert_expires: Jan 31 16:28:37 2027 GMT
  host: joinvoy.com
  hsts: null
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Joinvoy Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Joinvoy, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Joinvoy
provider_slug: joinvoy
slug: joinvoy-domain-security
source_filename: joinvoy-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-14'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: joinvoy.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 31 16:28:37 2027 GMT\n  hsts: null\ndomains:\n- domain: joinvoy.com\n  dnssec: false\n  caa:\n  - 0 issue \"amazon.com\"\n  - 0 issue \"amazonaws.com\"\n  - 0 issue \"amazontrust.com\"\n  - 0 issue \"awstrust.com\"\n  - 0 issue \"certainly.com\"\n  - 0 issue \"digicert.com\"\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-14'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/joinvoy/security/joinvoy-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Health
- Wellness
- Weight Loss
- Menopause
- Testosterone
---
