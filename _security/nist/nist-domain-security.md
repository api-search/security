---
api_specs:
- filename: nist-cves-api-openapi.yml
  format: yaml
  label: National Institute of Standards and Technology (NIST) Cves API
  slug: nist-cves-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nist/openapi/nist-cves-api-openapi.yml
- filename: nist-cpe-api-openapi.yml
  format: yaml
  label: National Institute of Standards and Technology (NIST) CPE API
  slug: nist-cpe-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nist/openapi/nist-cpe-api-openapi.yml
- filename: nist-cve-history-api-openapi.yml
  format: yaml
  label: National Institute of Standards and Technology (NIST) CVE History API
  slug: nist-cve-history-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nist/openapi/nist-cve-history-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-11'
    published: false
  dnssec: true
  domain: nist.gov
  spf: true
hosts:
- cert_expires: Jan 20 08:12:29 2027 GMT
  host: www.nist.gov
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
- cert_expires: Jan 26 11:24:38 2027 GMT
  host: nvd.nist.gov
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
- cert_expires: Jan 16 12:23:45 2027 GMT
  host: webbook.nist.gov
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: National Institute of Standards and Technology (NIST) Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for National Institute of Standards and Technology (NIST), probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: National Institute of Standards and Technology (NIST)
provider_slug: nist
slug: nist-domain-security
source_filename: nist-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-11'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.nist.gov\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 20 08:12:29 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: nvd.nist.gov\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 26 11:24:38 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: webbook.nist.gov\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 16 12:23:45 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: nist.gov\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-11'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/nist/security/nist-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Cybersecurity
- Government
- Measurements
- Research
- Scientific Data
- Standards
---
