---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-03'
    published: false
  dnssec: false
  domain: handsfreelabs.com
  spf: true
hosts:
- cert_expires: Feb 13 07:38:07 2027 GMT
  host: handsfreelabs.com
  hsts: true
  hsts_max_age: 7889238
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: HandsFree Labs, Inc. Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for HandsFree Labs, Inc., probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: HandsFree Labs, Inc.
provider_slug: handsfree-labs-inc
slug: handsfree-labs-inc-domain-security
source_filename: handsfree-labs-inc-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-03'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: handsfreelabs.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 13 07:38:07 2027 GMT\n  hsts: true\n  hsts_max_age: 7889238\ndomains:\n- domain: handsfreelabs.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-03'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/handsfree-labs-inc/security/handsfree-labs-inc-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Footwear
- Licensing
- Patents
- Technology
- Performance
- Outdoor
---
