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
  domain: indinfravit.com
  spf: true
hosts:
- host: www.indinfravit.com
  https: false
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Indinfravit Trust Bom Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Indinfravit Trust Bom, probed live across 1 host(s) and 1 registrable domain(s). Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Indinfravit Trust Bom
provider_slug: indinfravit-trust-bom
slug: indinfravit-trust-bom-domain-security
source_filename: indinfravit-trust-bom-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-15'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.indinfravit.com\n  https: false\ndomains:\n- domain: indinfravit.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-15'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/indinfravit-trust-bom/security/indinfravit-trust-bom-domain-security.yml
summary_line: DMARC
tags:
- Company
---
