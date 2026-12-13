---
api_specs:
- filename: cloudonix-v1-openapi.yml
  format: yaml
  label: Cloudonix V1 API
  slug: cloudonix-v1-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cloudonix/openapi/_original/cloudonix-v1-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-11-29'
    published: false
  dnssec: false
  domain: cloudonix.com
  spf: true
hosts:
- cert_expires: Mar 31 23:59:59 2027 GMT
  host: www.cloudonix.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Cloudonix Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Cloudonix, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Cloudonix
provider_slug: cloudonix
slug: cloudonix-domain-security
source_filename: cloudonix-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-29'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.cloudonix.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 31 23:59:59 2027 GMT\n  hsts: false\ndomains:\n- domain: cloudonix.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-11-29'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/cloudonix/security/cloudonix-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Telephony
- Artificial Intelligence
- Voice
- Platform
---
