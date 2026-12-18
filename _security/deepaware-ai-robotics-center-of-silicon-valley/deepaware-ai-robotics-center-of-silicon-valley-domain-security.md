---
description: ''
domains:
- caa:
  - 0 issue "pki.goog"
  - 0 issue "sectigo.com"
  - 0 issue "letsencrypt.org"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-15'
    published: false
  dnssec: false
  domain: roboticscenter.ai
  spf: true
hosts:
- cert_expires: Feb 19 05:23:05 2027 GMT
  host: roboticscenter.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: DeepAware AI (Robotics Center of Silicon Valley) Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for DeepAware AI (Robotics Center of Silicon Valley), probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: DeepAware AI (Robotics Center of Silicon Valley)
provider_slug: deepaware-ai-robotics-center-of-silicon-valley
slug: deepaware-ai-robotics-center-of-silicon-valley-domain-security
source_filename: deepaware-ai-robotics-center-of-silicon-valley-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-15'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: roboticscenter.ai\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 19 05:23:05 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: roboticscenter.ai\n  dnssec: false\n  caa:\n  - 0 issue \"pki.goog\"\n  - 0 issue \"sectigo.com\"\n  - 0 issue \"letsencrypt.org\"\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-15'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/deepaware-ai-robotics-center-of-silicon-valley/security/deepaware-ai-robotics-center-of-silicon-valley-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Robotics
- Humanoid Robots
- Robot Leasing
- Robot Learning
- Training Data
- Teleoperation
- Y Combinator
---
