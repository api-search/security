---
api_specs:
- filename: citedby-eu-ai-access-api-openapi.yml
  format: yaml
  label: CitedBy AI access API
  slug: citedby-eu-ai-access-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/citedby-eu/openapi/citedby-eu-ai-access-api-openapi.yml
description: ''
domains:
- caa:
  - 0 iodef "mailto:support@citedby.eu"
  - 0 issue "letsencrypt.org"
  - 0 issuewild ";"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-11-22'
    published: false
  dnssec: false
  domain: citedby.eu
  spf: true
hosts:
- cert_expires: Jan 11 09:28:30 2027 GMT
  host: citedby.eu
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: CitedBy Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for CitedBy, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: CitedBy
provider_slug: citedby-eu
slug: citedby-eu-domain-security
source_filename: citedby-eu-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-22'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: citedby.eu\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 11 09:28:30 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: citedby.eu\n  dnssec: false\n  caa:\n  - 0 iodef \"mailto:support@citedby.eu\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issuewild \";\"\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-11-22'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/citedby-eu/security/citedby-eu-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Artificial Intelligence
- SEO
- Website Audit
- Accessibility
---
