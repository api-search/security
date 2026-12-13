---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-01'
    published: false
  dnssec: false
  domain: emeraldcloudlab.com
  spf: true
hosts:
- cert_expires: Dec 16 15:19:32 2026 GMT
  host: www.emeraldcloudlab.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Emerald Cloud Lab Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Emerald Cloud Lab, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Emerald Cloud Lab
provider_slug: emerald-cloud-lab
slug: emerald-cloud-lab-domain-security
source_filename: emerald-cloud-lab-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-01'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.emeraldcloudlab.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Dec 16 15:19:32 2026 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: emeraldcloudlab.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-01'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/emerald-cloud-lab/security/emerald-cloud-lab-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Life Sciences
- Cloud Lab
- Automation
- Research
---
