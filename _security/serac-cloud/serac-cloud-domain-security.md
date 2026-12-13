---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-11-24'
    published: false
  dnssec: true
  domain: serac.cloud
  spf: true
hosts:
- host: serac.cloud
  https: false
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: serac-cloud Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for serac-cloud, probed live across 1 host(s) and 1 registrable domain(s). Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: serac-cloud
provider_slug: serac-cloud
slug: serac-cloud-domain-security
source_filename: serac-cloud-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: serac.cloud\n  https: false\ndomains:\n- domain: serac.cloud\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-11-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/serac-cloud/security/serac-cloud-domain-security.yml
summary_line: DNSSEC · DMARC
tags:
- Company
---
