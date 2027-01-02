---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-14'
    published: false
  dnssec: false
  domain: recoverycentersofamerica.com
  spf: true
hosts:
- cert_expires: Jan 24 18:05:36 2027 GMT
  host: recoverycentersofamerica.com
  hsts: true
  hsts_max_age: 300
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Recovery Centers of America Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Recovery Centers of America, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Recovery Centers of America
provider_slug: recoverycentersofamerica
slug: recoverycentersofamerica-domain-security
source_filename: recoverycentersofamerica-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-14'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: recoverycentersofamerica.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 24 18:05:36 2027 GMT\n  hsts: true\n  hsts_max_age: 300\ndomains:\n- domain: recoverycentersofamerica.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-14'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/recoverycentersofamerica/security/recoverycentersofamerica-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Healthcare
- Addiction Treatment
- Mental Health
- Rehabilitation
---
