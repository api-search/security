---
api_specs:
- filename: university-of-twente-energy-api-openapi.yml
  format: yaml
  label: University of Twente Energy API
  slug: energy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/university-of-twente/openapi/university-of-twente-energy-api-openapi.yml
- filename: university-of-twente-dashboard-api-openapi.yml
  format: yaml
  label: University of Twente Dashboard API
  slug: university-of-twente-dashboard-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/university-of-twente/openapi/university-of-twente-dashboard-api-openapi.yml
description: ''
domains:
- caa:
  - 0 issue "harica.gr"
  - 0 issuemail "harica.gr"
  - 0 issue "letsencrypt.org"
  - 0 iodef "mailto:scs-ra@utwente.nl"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-09'
    published: false
  dnssec: true
  domain: utwente.nl
  spf: true
hosts:
- cert_expires: Mar 27 05:23:48 2027 GMT
  host: www.utwente.nl
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
- cert_expires: Feb  6 02:22:11 2027 GMT
  host: energydata.utwente.nl
  hsts: false
  https: true
  tls_version: TLSv1.3
- cert_expires: Feb  6 02:22:19 2027 GMT
  host: energyapi.utwente.nl
  hsts: null
  https: true
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: University of Twente Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for University of Twente, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: University of Twente
provider_slug: university-of-twente
slug: university-of-twente-domain-security
source_filename: university-of-twente-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-09'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.utwente.nl\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 27 05:23:48 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: energydata.utwente.nl\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  6 02:22:11 2027 GMT\n  hsts: false\n- host: energyapi.utwente.nl\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  6 02:22:19 2027 GMT\n  hsts: null\ndomains:\n- domain: utwente.nl\n  dnssec: true\n  caa:\n  - 0 issue \"harica.gr\"\n  - 0 issuemail \"harica.gr\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 iodef \"mailto:scs-ra@utwente.nl\"\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-09'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/university-of-twente/security/university-of-twente-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- University
- Higher Education
- Education
- Technical University
- Netherlands
- Europe
- Open Data
- Energy
- Sustainability
- Research Data
- Identity Federation
- Student Mobility
- Open Science
---
