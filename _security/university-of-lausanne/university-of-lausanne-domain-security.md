---
api_specs:
- filename: university-of-lausanne-projects-json-api-openapi.yml
  format: yaml
  label: SPICA Atlas Projects.json API
  slug: university-of-lausanne-projects-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/university-of-lausanne/openapi/university-of-lausanne-projects-json-api-openapi.yml
- filename: university-of-lausanne-projects-api-openapi.yml
  format: yaml
  label: SPICA Atlas Projects API
  slug: university-of-lausanne-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/university-of-lausanne/openapi/university-of-lausanne-projects-api-openapi.yml
- filename: university-of-lausanne-core-api-openapi.yml
  format: yaml
  label: IRIS Repository Core API (DSpace REST)
  slug: university-of-lausanne-core-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/university-of-lausanne/openapi/university-of-lausanne-core-api-openapi.yml
- filename: university-of-lausanne-discover-api-openapi.yml
  format: yaml
  label: IRIS Repository Discover API (DSpace Discovery)
  slug: university-of-lausanne-discover-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/university-of-lausanne/openapi/university-of-lausanne-discover-api-openapi.yml
- filename: university-of-lausanne-iris-repository-dspace-rest-api-api-openapi.yml
  format: yaml
  label: IRIS Repository API root (DSpace REST)
  slug: university-of-lausanne-iris-repository-dspace-rest-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/university-of-lausanne/openapi/university-of-lausanne-iris-repository-dspace-rest-api-api-openapi.yml
description: ''
domains:
- caa:
  - 0 iodef "mailto:pki@unil.ch"
  - 0 issuewild "digicert.com"
  - 0 issue "digicert.com"
  - 0 issue "letsencrypt.org"
  - 0 issuewild "letsencrypt.org"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-09'
    published: false
  dnssec: true
  domain: unil.ch
  spf: true
hosts:
- cert_expires: Mar  8 06:00:59 2027 GMT
  host: www.unil.ch
  hsts: true
  hsts_max_age: 32140800
  https: true
  tls_version: TLSv1.3
- cert_expires: Mar  8 06:00:03 2027 GMT
  host: spica.unil.ch
  hsts: false
  https: true
  tls_version: TLSv1.3
- cert_expires: Mar  8 10:25:27 2027 GMT
  host: iris.unil.ch
  hsts: null
  https: true
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: University of Lausanne Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for University of Lausanne, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: University of Lausanne
provider_slug: university-of-lausanne
slug: university-of-lausanne-domain-security
source_filename: university-of-lausanne-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-09'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.unil.ch\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  8 06:00:59 2027 GMT\n  hsts: true\n  hsts_max_age: 32140800\n- host: spica.unil.ch\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  8 06:00:03 2027 GMT\n  hsts: false\n- host: iris.unil.ch\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  8 10:25:27 2027 GMT\n  hsts: null\ndomains:\n- domain: unil.ch\n  dnssec: true\n  caa:\n  - 0 iodef \"mailto:pki@unil.ch\"\n  - 0 issuewild \"digicert.com\"\n  - 0 issue \"digicert.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issuewild \"letsencrypt.org\"\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-09'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/university-of-lausanne/security/university-of-lausanne-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Education
- Higher Education
- University
- Switzerland
- Open Science
- Research Data
- Institutional Repository
- Research Repository
- Identity Federation
- OAI-PMH
- Course Catalog
- Research Computing
---
