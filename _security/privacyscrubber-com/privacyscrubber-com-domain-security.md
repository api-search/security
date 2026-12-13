---
api_specs:
- filename: privacyscrubber-com-well-known-openapi.json
  format: json
  label: PrivacyScrubber Zero-Trust Data Sanitization (ZTDS) Discovery Spec .well-known API
  slug: privacyscrubber-zero-trust-data-sanitization-ztds-discovery-spec-well-known-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/privacyscrubber-com/openapi/_original/privacyscrubber-com-well-known-openapi.json
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-30'
    published: false
  dnssec: false
  domain: privacyscrubber.com
  spf: true
hosts:
- cert_expires: Jan 25 13:38:43 2027 GMT
  host: privacyscrubber.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: PrivacyScrubber Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for PrivacyScrubber, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: PrivacyScrubber
provider_slug: privacyscrubber-com
slug: privacyscrubber-com-domain-security
source_filename: privacyscrubber-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-30'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: privacyscrubber.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 25 13:38:43 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: privacyscrubber.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-30'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/privacyscrubber-com/security/privacyscrubber-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- PII Redaction
- AI Privacy
- Document Scrubbing
- Compliance
- Enterprise Security
- Developer SDK
- Chrome Extension
- On-Premises
---
