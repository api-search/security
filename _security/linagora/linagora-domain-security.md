---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-11-24'
    published: false
  dnssec: false
  domain: linagora.com
  spf: true
hosts:
- host: linagora.com
  https: false
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Linagora Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Linagora, probed live across 1 host(s) and 1 registrable domain(s). Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Linagora
provider_slug: linagora
slug: linagora-domain-security
source_filename: linagora-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: linagora.com\n  https: false\ndomains:\n- domain: linagora.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-11-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/linagora/security/linagora-domain-security.yml
summary_line: DMARC
tags:
- Company
- Open Source
- Collaboration
- Email
- File Sharing
- JMAP
- France
---
