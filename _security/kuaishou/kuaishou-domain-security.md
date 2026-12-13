---
api_specs:
- filename: kuaishou-openapi-generated.yml
  format: yaml
  label: Kuaishou API
  slug: kuaishou-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kuaishou/openapi/_ae-authored/kuaishou-openapi-generated.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-27'
    published: false
  dnssec: false
  domain: kuaishou.com
  spf: true
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-11-27'
    published: false
  dnssec: false
  domain: kwai.com
  spf: true
hosts:
- cert_expires: Feb 26 06:51:24 2027 GMT
  host: www.kuaishou.com
  hsts: false
  https: true
  tls_version: TLSv1.2
- cert_expires: Feb 26 06:51:24 2027 GMT
  host: open.kuaishou.com
  hsts: false
  https: true
  tls_version: TLSv1.2
- cert_expires: Feb 22 06:29:40 2027 GMT
  host: developers.kwai.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Kuaishou Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Kuaishou, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.2); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Kuaishou
provider_slug: kuaishou
slug: kuaishou-domain-security
source_filename: kuaishou-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-27'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.kuaishou.com\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Feb 26 06:51:24 2027 GMT\n  hsts: false\n- host: open.kuaishou.com\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Feb 26 06:51:24 2027 GMT\n  hsts: false\n- host: developers.kwai.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 22 06:29:40 2027 GMT\n  hsts: false\ndomains:\n- domain: kuaishou.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-27'\n    published: false\n- domain: kwai.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-11-27'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/kuaishou/security/kuaishou-domain-security.yml
summary_line: TLSv1.2 · DMARC
tags:
- Company
- Consumer
- Social
- Video
- Short Video
- Live Streaming
- Advertising
- Marketing
- Social Media
- Content
- China
- Artificial Intelligence
- Generative AI
- Machine Learning
- MCP
---
