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
  domain: cloudbolt.io
  spf: true
hosts:
- cert_expires: Jan 24 14:40:01 2027 GMT
  host: www.cloudbolt.io
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: CloudBolt Software Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for CloudBolt Software, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: CloudBolt Software
provider_slug: cloudbolt-software
slug: cloudbolt-software-domain-security
source_filename: cloudbolt-software-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-14'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.cloudbolt.io\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 24 14:40:01 2027 GMT\n  hsts: false\ndomains:\n- domain: cloudbolt.io\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-14'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/cloudbolt-software/security/cloudbolt-software-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Cloud Management
- Kubernetes
- Cost Optimization
- Multi-Cloud
- Automation
- Company
---
