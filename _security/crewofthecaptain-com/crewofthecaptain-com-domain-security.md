---
api_specs:
- filename: crewofthecaptain-com-types-api-openapi.yml
  format: yaml
  label: Crew of the Captain Types API
  slug: crewofthecaptain-com-types-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/crewofthecaptain-com/openapi/crewofthecaptain-com-types-api-openapi.yml
- filename: crewofthecaptain-com-validation-api-openapi.yml
  format: yaml
  label: Crew of the Captain Validation API
  slug: crewofthecaptain-com-validation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/crewofthecaptain-com/openapi/crewofthecaptain-com-validation-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: crewofthecaptain.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Mar  8 19:20:22 2027 GMT
  host: crewofthecaptain.com
  hsts: false
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- host: validate.crewofthecaptain.com
  https: false
  https_record:
    present: false
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Crew of the Captain Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Crew of the Captain, probed live across 2 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Crew of the Captain
provider_slug: crewofthecaptain-com
slug: crewofthecaptain-com-domain-security
source_filename: crewofthecaptain-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: crewofthecaptain.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  8 19:20:22 2027 GMT\n  hsts: false\n- host: validate.crewofthecaptain.com\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: crewofthecaptain.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/crewofthecaptain-com/security/crewofthecaptain-com-domain-security.yml
summary_line: TLSv1.3
tags:
- Software House
- Web Development
- Marketplace Apps
- Creative Tools
- Automation
---
