---
api_specs:
- filename: ultrahuman-metrics-api-openapi.yml
  format: yaml
  label: Ultrahuman Metrics API
  slug: ultrahuman-metrics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ultrahuman/openapi/ultrahuman-metrics-api-openapi.yml
- filename: ultrahuman-user-api-openapi.yml
  format: yaml
  label: Ultrahuman User API
  slug: ultrahuman-user-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ultrahuman/openapi/ultrahuman-user-api-openapi.yml
- filename: ultrahuman-oauth-api-openapi.yml
  format: yaml
  label: Ultrahuman O Auth API
  slug: ultrahuman-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ultrahuman/openapi/ultrahuman-oauth-api-openapi.yml
description: ''
domains:
- caa:
  - 0 issue "pki.goog"
  - 0 issuewild "amazon.com"
  - 0 issuewild "certainly.com"
  - 0 issuewild "letsencrypt.org"
  - 0 issue "amazon.com"
  - 0 issue "certainly.com"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-12'
    published: false
  dnssec: false
  domain: ultrahuman.com
  spf: true
hosts:
- cert_expires: Jan 20 12:58:09 2027 GMT
  host: www.ultrahuman.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
- cert_expires: Mar  2 04:28:22 2027 GMT
  host: partner.ultrahuman.com
  hsts: true
  hsts_max_age: 300
  https: true
  tls_version: TLSv1.3
- cert_expires: Feb 26 07:42:54 2027 GMT
  host: vision.ultrahuman.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Ultrahuman Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Ultrahuman, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Ultrahuman
provider_slug: ultrahuman
slug: ultrahuman-domain-security
source_filename: ultrahuman-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-12'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.ultrahuman.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 20 12:58:09 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: partner.ultrahuman.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  2 04:28:22 2027 GMT\n  hsts: true\n  hsts_max_age: 300\n- host: vision.ultrahuman.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 26 07:42:54 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: ultrahuman.com\n  dnssec: false\n  caa:\n  - 0 issue \"pki.goog\"\n  - 0 issuewild \"amazon.com\"\n  - 0 issuewild \"certainly.com\"\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issue \"amazon.com\"\n  - 0 issue \"certainly.com\"\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-12'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/ultrahuman/security/ultrahuman-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Wearables
- Smart Ring
- Health
- Metabolic Health
- Sleep
- HRV
- Recovery
- CGM
- Glucose
- Digital Health
---
