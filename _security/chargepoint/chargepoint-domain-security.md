---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-08'
    published: false
  dnssec: false
  domain: chargepoint.com
  spf: true
hosts:
- cert_expires: Dec 30 15:01:51 2026 GMT
  host: www.chargepoint.com
  hsts: true
  hsts_max_age: 300
  https: true
  tls_version: TLSv1.2
- cert_expires: Jan 25 04:20:44 2027 GMT
  host: partner.chargepoint.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: ChargePoint Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for ChargePoint, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.2); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: ChargePoint
provider_slug: chargepoint
slug: chargepoint-domain-security
source_filename: chargepoint-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-08'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.chargepoint.com\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Dec 30 15:01:51 2026 GMT\n  hsts: true\n  hsts_max_age: 300\n- host: partner.chargepoint.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 25 04:20:44 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: chargepoint.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-08'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/chargepoint/security/chargepoint-domain-security.yml
summary_line: TLSv1.2 · HSTS · DMARC
tags:
- EV Charging
- Electric Vehicles
- Fleet Management
- Energy Management
- Transportation
- Mobility
---
