---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-15'
    published: false
  dnssec: false
  domain: deployrobotics.co
  spf: true
hosts:
- cert_expires: Feb 10 04:31:14 2027 GMT
  host: deployrobotics.co
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Deploy Robotics Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Deploy Robotics, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Deploy Robotics
provider_slug: deploy-robotics
slug: deploy-robotics-domain-security
source_filename: deploy-robotics-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-15'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: deployrobotics.co\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 10 04:31:14 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: deployrobotics.co\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-15'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/deploy-robotics/security/deploy-robotics-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Robotics
- Warehouse Automation
- Logistics
- Fulfillment
- Artificial Intelligence
- Y Combinator
---
