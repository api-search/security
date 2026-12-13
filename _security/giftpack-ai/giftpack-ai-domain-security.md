---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-02'
    published: false
  dnssec: false
  domain: giftpack.ai
  spf: true
hosts:
- host: giftpack.ai
  https: false
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Giftpack AI Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Giftpack AI, probed live across 1 host(s) and 1 registrable domain(s). Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Giftpack AI
provider_slug: giftpack-ai
slug: giftpack-ai-domain-security
source_filename: giftpack-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-02'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: giftpack.ai\n  https: false\ndomains:\n- domain: giftpack.ai\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-02'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/giftpack-ai/security/giftpack-ai-domain-security.yml
summary_line: DMARC
tags:
- Company
- Merchandise
- Rewards
- Artificial Intelligence
- Global
---
