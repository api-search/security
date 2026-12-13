---
api_specs:
- filename: indeed-candidates-api-openapi.yml
  format: yaml
  label: Indeed Candidates API
  slug: indeed-candidates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/indeed/openapi/indeed-candidates-api-openapi.yml
- filename: indeed-employers-api-openapi.yml
  format: yaml
  label: Indeed Employers API
  slug: indeed-employers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/indeed/openapi/indeed-employers-api-openapi.yml
- filename: indeed-jobs-api-openapi.yml
  format: yaml
  label: Indeed Jobs API
  slug: indeed-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/indeed/openapi/indeed-jobs-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-09'
    published: false
  dnssec: true
  domain: indeed.com
  spf: true
hosts:
- cert_expires: Jan 11 20:15:22 2027 GMT
  host: www.indeed.com
  hsts: null
  https: true
  tls_version: TLSv1.3
- cert_expires: Feb 23 07:41:55 2027 GMT
  host: developer.indeed.com
  hsts: null
  https: true
  tls_version: TLSv1.3
- host: api.indeed.com
  https: false
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Indeed Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Indeed, probed live across 3 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Indeed
provider_slug: indeed
slug: indeed-domain-security
source_filename: indeed-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-09'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.indeed.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 11 20:15:22 2027 GMT\n  hsts: null\n- host: developer.indeed.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 23 07:41:55 2027 GMT\n  hsts: null\n- host: api.indeed.com\n  https: false\ndomains:\n- domain: indeed.com\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-09'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/indeed/security/indeed-domain-security.yml
summary_line: TLSv1.3 · DNSSEC · DMARC
tags:
- Careers
- Employment
- Hiring
- Job Search
- Job
- Recruiting
---
