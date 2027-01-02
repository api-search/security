---
api_specs:
- filename: rirlift-com-exercises-api-openapi.yml
  format: yaml
  label: RIRLift Exercises API
  slug: rirlift-com-exercises-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rirlift-com/openapi/rirlift-com-exercises-api-openapi.yml
- filename: rirlift-com-program-drafts-api-openapi.yml
  format: yaml
  label: RIRLift Program Drafts API
  slug: rirlift-com-program-drafts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rirlift-com/openapi/rirlift-com-program-drafts-api-openapi.yml
- filename: rirlift-com-program-format-api-openapi.yml
  format: yaml
  label: RIRLift Program Format API
  slug: rirlift-com-program-format-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rirlift-com/openapi/rirlift-com-program-format-api-openapi.yml
- filename: rirlift-com-rir-accuracy-api-openapi.yml
  format: yaml
  label: RIRLift Rir Accuracy API
  slug: rirlift-com-rir-accuracy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rirlift-com/openapi/rirlift-com-rir-accuracy-api-openapi.yml
- filename: rirlift-com-training-api-openapi.yml
  format: yaml
  label: RIRLift Training API
  slug: rirlift-com-training-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rirlift-com/openapi/rirlift-com-training-api-openapi.yml
- filename: rirlift-com-volume-recovery-api-openapi.yml
  format: yaml
  label: RIRLift Volume Recovery API
  slug: rirlift-com-volume-recovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rirlift-com/openapi/rirlift-com-volume-recovery-api-openapi.yml
- filename: rirlift-com-workouts-api-openapi.yml
  format: yaml
  label: RIRLift Workouts API
  slug: rirlift-com-workouts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rirlift-com/openapi/rirlift-com-workouts-api-openapi.yml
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
  domain: rirlift.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 18 17:29:56 2027 GMT
  host: rirlift.com
  hsts: true
  hsts_max_age: 31536000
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
- cert_expires: Feb 10 12:28:41 2027 GMT
  host: www.rirlift.com
  hsts: true
  hsts_max_age: 31536000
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
- cert_expires: Feb 11 02:50:19 2027 GMT
  host: mcp.rirlift.com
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
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: RIRLift Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for RIRLift, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: RIRLift
provider_slug: rirlift-com
slug: rirlift-com-domain-security
source_filename: rirlift-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: rirlift.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 18 17:29:56 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: www.rirlift.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 10 12:28:41 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: mcp.rirlift.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 11 02:50:19 2027 GMT\n  hsts: false\ndomains:\n- domain: rirlift.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n\
  \  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/rirlift-com/security/rirlift-com-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Workout Tracker
- Weightlifting
---
