---
api_specs:
- filename: policyforge-co-consent-api-openapi.yml
  format: yaml
  label: PolicyForge Consent API
  slug: policyforge-co-consent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/policyforge-co/openapi/policyforge-co-consent-api-openapi.yml
- filename: policyforge-co-policies-api-openapi.yml
  format: yaml
  label: PolicyForge Policies API
  slug: policyforge-co-policies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/policyforge-co/openapi/policyforge-co-policies-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-21'
    published: false
  dnssec: false
  domain: policyforge.co
  spf: true
hosts:
- cert_expires: Feb 19 05:08:12 2027 GMT
  host: policyforge.co
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: PolicyForge Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for PolicyForge, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: PolicyForge
provider_slug: policyforge-co
slug: policyforge-co-domain-security
source_filename: policyforge-co-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-21'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: policyforge.co\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 19 05:08:12 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: policyforge.co\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-21'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/policyforge-co/security/policyforge-co-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Privacy
- Artificial Intelligence
- Software-as-a-Service
- Compliance
- GDPR
- CCPA
---
