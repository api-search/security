---
api_specs:
- filename: dignifi-openapi-generated.yml
  format: yaml
  label: DigniFi API
  slug: dignifi-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dignifi/openapi/_ae-authored/dignifi-openapi-generated.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-11-30'
    published: false
  dnssec: false
  domain: dignifi.com
  spf: true
hosts:
- cert_expires: Feb 24 02:35:22 2027 GMT
  host: www.dignifi.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: DigniFi Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for DigniFi, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: DigniFi
provider_slug: dignifi
slug: dignifi-domain-security
source_filename: dignifi-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-30'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.dignifi.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 24 02:35:22 2027 GMT\n  hsts: false\ndomains:\n- domain: dignifi.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-11-30'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/dignifi/security/dignifi-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Automotive
- Financing
- Consumer Loans
- Powersport
- RV
---
