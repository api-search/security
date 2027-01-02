---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-14'
    published: false
  dnssec: true
  domain: manipalhospitals.com
  spf: true
hosts:
- host: manipalhospitals.com
  https: false
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Manipal Hospitals Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Manipal Hospitals, probed live across 1 host(s) and 1 registrable domain(s). Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Manipal Hospitals
provider_slug: manipal-hospitals
slug: manipal-hospitals-domain-security
source_filename: manipal-hospitals-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-14'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: manipalhospitals.com\n  https: false\ndomains:\n- domain: manipalhospitals.com\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-14'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/manipal-hospitals/security/manipal-hospitals-domain-security.yml
summary_line: DNSSEC · DMARC
tags:
- Company
---
