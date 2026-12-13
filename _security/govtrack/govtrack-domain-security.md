---
api_specs:
- filename: api
  format: yaml
  label: GovTrack REST API
  slug: govtrack-api
  spec_type: OpenAPI
  url: https://www.govtrack.us/developers/api
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-10'
    published: false
  dnssec: false
  domain: govtrack.us
  spf: true
hosts:
- cert_expires: Jan 12 19:08:54 2027 GMT
  host: www.govtrack.us
  hsts: null
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: GovTrack Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for GovTrack, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: GovTrack
provider_slug: govtrack
slug: govtrack-domain-security
source_filename: govtrack-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-10'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.govtrack.us\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 12 19:08:54 2027 GMT\n  hsts: null\ndomains:\n- domain: govtrack.us\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-10'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/govtrack/security/govtrack-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Government
- Legislative
- Congress
- Bills
- Voting Records
- Political Data
- Open Government
- United States
---
