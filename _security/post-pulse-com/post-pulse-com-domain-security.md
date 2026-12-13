---
api_specs:
- filename: post-pulse-com-openapi-generated.yml
  format: yaml
  label: PostPulse API
  slug: post-pulse-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/post-pulse-com/openapi/_ae-authored/post-pulse-com-openapi-generated.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-11-21'
    published: false
  dnssec: false
  domain: post-pulse.com
  spf: true
hosts:
- cert_expires: Dec 30 13:53:36 2026 GMT
  host: post-pulse.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: PostPulse Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for PostPulse, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: PostPulse
provider_slug: post-pulse-com
slug: post-pulse-com-domain-security
source_filename: post-pulse-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-21'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: post-pulse.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Dec 30 13:53:36 2026 GMT\n  hsts: false\ndomains:\n- domain: post-pulse.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-11-21'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/post-pulse-com/security/post-pulse-com-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Social Media
- Automation
- Artificial Intelligence
- Integration
- Marketing
---
