---
api_specs:
- filename: elastifile-com-auth-api-openapi.yml
  format: yaml
  label: Elastifile Auth API
  slug: elastifile-com-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elastifile-com/openapi/elastifile-com-auth-api-openapi.yml
- filename: elastifile-com-projects-api-openapi.yml
  format: yaml
  label: Elastifile Projects API
  slug: elastifile-com-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elastifile-com/openapi/elastifile-com-projects-api-openapi.yml
- filename: elastifile-com-projects-project-events-api-openapi.yml
  format: yaml
  label: Elastifile Projects/<project>/events API
  slug: elastifile-com-projects-project-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elastifile-com/openapi/elastifile-com-projects-project-events-api-openapi.yml
- filename: elastifile-com-projects-project-instances-api-openapi.yml
  format: yaml
  label: Elastifile Projects/<project>/instances API
  slug: elastifile-com-projects-project-instances-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elastifile-com/openapi/elastifile-com-projects-project-instances-api-openapi.yml
- filename: elastifile-com-projects-project-operation-api-openapi.yml
  format: yaml
  label: Elastifile Projects/<project>/operation API
  slug: elastifile-com-projects-project-operation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elastifile-com/openapi/elastifile-com-projects-project-operation-api-openapi.yml
- filename: elastifile-com-projects-project-service-class-api-openapi.yml
  format: yaml
  label: Elastifile Projects/<project>/service Class API
  slug: elastifile-com-projects-project-service-class-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elastifile-com/openapi/elastifile-com-projects-project-service-class-api-openapi.yml
- filename: elastifile-com-projects-project-snapshots-api-openapi.yml
  format: yaml
  label: Elastifile Projects/<project>/snapshots API
  slug: elastifile-com-projects-project-snapshots-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elastifile-com/openapi/elastifile-com-projects-project-snapshots-api-openapi.yml
- filename: elastifile-com-regions-api-openapi.yml
  format: yaml
  label: Elastifile Regions API
  slug: elastifile-com-regions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elastifile-com/openapi/elastifile-com-regions-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-15'
    published: false
  dnssec: false
  domain: elastifile.com
  spf: true
hosts:
- cert_expires: Jan  8 11:11:52 2027 GMT
  host: www.elastifile.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Elastifile Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Elastifile, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Elastifile
provider_slug: elastifile-com
slug: elastifile-com-domain-security
source_filename: elastifile-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-15'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.elastifile.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan  8 11:11:52 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: elastifile.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-15'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/elastifile-com/security/elastifile-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Cloud Storage
- File Storage
- Enterprise Storage
- Acquired
- Google Cloud
---
