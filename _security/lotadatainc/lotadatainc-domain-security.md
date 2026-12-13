---
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-06'
    published: false
  dnssec: false
  domain: lotadata.com
  spf: true
hosts:
- host: platform.lotadata.com
  https: false
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: LotaData, Inc. Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for LotaData, Inc., probed live across 1 host(s) and 1 registrable domain(s). Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: LotaData, Inc.
provider_slug: lotadatainc
slug: lotadatainc-domain-security
source_filename: lotadatainc-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-06'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: platform.lotadata.com\n  https: false\ndomains:\n- domain: lotadata.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-06'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/lotadatainc/security/lotadatainc-domain-security.yml
summary_line: no transport/DNS hardening detected
tags:
- Company
- People Intelligence
- Location Analytics
- Software-as-a-Service
- San Francisco
---
