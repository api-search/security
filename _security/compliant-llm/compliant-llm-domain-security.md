---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-14'
    published: false
  dnssec: false
  domain: compliantllm.com
  spf: true
hosts:
- cert_expires: Feb 15 17:29:13 2027 GMT
  host: www.compliantllm.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Compliant-LLM Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Compliant-LLM, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Compliant-LLM
provider_slug: compliant-llm
slug: compliant-llm-domain-security
source_filename: compliant-llm-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-14'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.compliantllm.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 15 17:29:13 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: compliantllm.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-14'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/compliant-llm/security/compliant-llm-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Artificial Intelligence
- Security
- Compliance
- Enterprise
- Generative AI
- Company
---
