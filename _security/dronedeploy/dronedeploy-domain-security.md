---
api_specs:
- filename: dronedeploy.postman_collection.json
  format: json
  label: DroneDeploy Projects and Plans API
  slug: dronedeploy-projects-and-plans-api
  spec_type: Postman
  url: https://artifacts.apis.io/dronedeploy/collections/dronedeploy.postman_collection.json
- filename: dronedeploy.postman_collection.json
  format: json
  label: DroneDeploy Maps and Exports API
  slug: dronedeploy-maps-and-exports-api
  spec_type: Postman
  url: https://artifacts.apis.io/dronedeploy/collections/dronedeploy.postman_collection.json
- filename: dronedeploy.postman_collection.json
  format: json
  label: DroneDeploy Annotations and Issues API
  slug: dronedeploy-annotations-and-issues-api
  spec_type: Postman
  url: https://artifacts.apis.io/dronedeploy/collections/dronedeploy.postman_collection.json
- filename: dronedeploy.postman_collection.json
  format: json
  label: DroneDeploy Uploads and Images API
  slug: dronedeploy-uploads-and-images-api
  spec_type: Postman
  url: https://artifacts.apis.io/dronedeploy/collections/dronedeploy.postman_collection.json
- filename: dronedeploy.postman_collection.json
  format: json
  label: DroneDeploy Users and Organizations API
  slug: dronedeploy-users-and-organizations-api
  spec_type: Postman
  url: https://artifacts.apis.io/dronedeploy/collections/dronedeploy.postman_collection.json
- filename: dronedeploy.postman_collection.json
  format: json
  label: DroneDeploy Reports API
  slug: dronedeploy-reports-api
  spec_type: Postman
  url: https://artifacts.apis.io/dronedeploy/collections/dronedeploy.postman_collection.json
- filename: dronedeploy.postman_collection.json
  format: json
  label: DroneDeploy Webhooks API
  slug: dronedeploy-webhooks-api
  spec_type: Postman
  url: https://artifacts.apis.io/dronedeploy/collections/dronedeploy.postman_collection.json
- filename: dronedeploy-openapi-generated.yml
  format: yaml
  label: DroneDeploy API
  slug: dronedeploy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dronedeploy/openapi/_ae-authored/dronedeploy-openapi-generated.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issuewild "pki.goog; cansignhttpexchanges=yes"
  - 0 issuewild "ssl.com"
  - 0 issue "amazon.com"
  - 0 issue "comodoca.com"
  - 0 issue "digicert.com; cansignhttpexchanges=yes"
  - 0 issue "letsencrypt.org"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: dronedeploy.com
  mta_sts: true
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: true
  txt_verifications:
  - anthropic
  - atlassian
  - docusign
  - google
  - microsoft
  - miro
  - notion
hosts:
- cert_expires: Feb  7 05:40:50 2027 GMT
  host: www.dronedeploy.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb 26 07:35:43 2027 GMT
  host: developer-docs.dronedeploy.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: DroneDeploy Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for DroneDeploy, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: DroneDeploy
provider_slug: dronedeploy
slug: dronedeploy-domain-security
source_filename: dronedeploy-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.dronedeploy.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  7 05:40:50 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: developer-docs.dronedeploy.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 26 07:35:43 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: dronedeploy.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issuewild \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issuewild \"ssl.com\"\n  - 0 issue \"amazon.com\"\n  - 0 issue \"comodoca.com\"\n  - 0 issue \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issue \"letsencrypt.org\"\n  spf: true\n  spf_all: ~all\n\
  \  txt_verifications:\n  - anthropic\n  - atlassian\n  - docusign\n  - google\n  - microsoft\n  - miro\n  - notion\n  mx: 2\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/dronedeploy/security/dronedeploy-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Drone Mapping
- Reality Capture
- Aerial Analytics
- Geospatial
- GraphQL
- Photogrammetry
---
