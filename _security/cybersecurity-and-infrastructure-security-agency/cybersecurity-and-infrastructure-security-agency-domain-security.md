---
api_specs:
- filename: cybersecurity-and-infrastructure-security-agency-kev-api-openapi.yml
  format: yaml
  label: Cybersecurity and Infrastructure Security Agency KEV API
  slug: cybersecurity-and-infrastructure-security-agency-kev-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cybersecurity-and-infrastructure-security-agency/openapi/cybersecurity-and-infrastructure-security-agency-kev-api-openapi.yml
- filename: cybersecurity-and-infrastructure-security-agency-schema-api-openapi.yml
  format: yaml
  label: Cybersecurity and Infrastructure Security Agency Schema API
  slug: cybersecurity-and-infrastructure-security-agency-schema-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cybersecurity-and-infrastructure-security-agency/openapi/cybersecurity-and-infrastructure-security-agency-schema-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-08'
    published: false
  dnssec: true
  domain: cisa.gov
  spf: true
hosts:
- cert_expires: Mar  3 23:59:59 2027 GMT
  host: www.cisa.gov
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Cybersecurity and Infrastructure Security Agency Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Cybersecurity and Infrastructure Security Agency, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Cybersecurity and Infrastructure Security Agency
provider_slug: cybersecurity-and-infrastructure-security-agency
slug: cybersecurity-and-infrastructure-security-agency-domain-security
source_filename: cybersecurity-and-infrastructure-security-agency-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-08'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.cisa.gov\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  3 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: cisa.gov\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-08'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/cybersecurity-and-infrastructure-security-agency/security/cybersecurity-and-infrastructure-security-agency-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Advisories
- AIS
- Binding Operational Directive
- CSAF
- CVE
- CWE
- Cybersecurity
- Federal Government
- Government
- ICS-CERT
- Information Sharing
- KEV
- Known Exploited Vulnerabilities
- Risk Management
- Security
- STIX
- TAXII
- Threat Intelligence
- Vulnerability Management
---
