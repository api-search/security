---
api_specs:
- filename: moments-lab-byos-credential-api-openapi.yml
  format: yaml
  label: Moments Lab BYOS Credential API
  slug: moments-lab-byos-credential-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/moments-lab/openapi/moments-lab-byos-credential-api-openapi.yml
- filename: moments-lab-event-api-openapi.yml
  format: yaml
  label: Moments Lab Event API
  slug: moments-lab-event-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/moments-lab/openapi/moments-lab-event-api-openapi.yml
- filename: moments-lab-just-index-api-openapi.yml
  format: yaml
  label: Moments Lab Just Index API
  slug: moments-lab-just-index-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/moments-lab/openapi/moments-lab-just-index-api-openapi.yml
- filename: moments-lab-live-recording-api-openapi.yml
  format: yaml
  label: Moments Lab Live recording API
  slug: moments-lab-live-recording-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/moments-lab/openapi/moments-lab-live-recording-api-openapi.yml
- filename: moments-lab-media-api-openapi.yml
  format: yaml
  label: Moments Lab Media API
  slug: moments-lab-media-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/moments-lab/openapi/moments-lab-media-api-openapi.yml
- filename: moments-lab-mediahub-api-openapi.yml
  format: yaml
  label: Moments Lab Media Hub API
  slug: moments-lab-mediahub-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/moments-lab/openapi/moments-lab-mediahub-api-openapi.yml
- filename: moments-lab-mediametadata-api-openapi.yml
  format: yaml
  label: Moments Lab Media Metadata API
  slug: moments-lab-mediametadata-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/moments-lab/openapi/moments-lab-mediametadata-api-openapi.yml
- filename: moments-lab-organisation-api-openapi.yml
  format: yaml
  label: Moments Lab Organisation API
  slug: moments-lab-organisation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/moments-lab/openapi/moments-lab-organisation-api-openapi.yml
- filename: moments-lab-program-api-openapi.yml
  format: yaml
  label: Moments Lab Program API
  slug: moments-lab-program-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/moments-lab/openapi/moments-lab-program-api-openapi.yml
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: momentslab.com
  mta_sts: true
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: true
  txt_verifications:
  - anthropic
  - apple
  - google
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: momentslab.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 11 10:34:45 2027 GMT
  host: momentslab.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: May 17 23:59:59 2027 GMT
  host: api.momentslab.io
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Moments Lab Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Moments Lab, probed live across 2 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Moments Lab
provider_slug: moments-lab
slug: moments-lab-domain-security
source_filename: moments-lab-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: momentslab.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 11 10:34:45 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.momentslab.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 17 23:59:59 2027 GMT\n  hsts: false\ndomains:\n- domain: momentslab.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - apple\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: momentslab.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts:\
  \ false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/moments-lab/security/moments-lab-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Artificial Intelligence
- Video
- Media
- Video Indexing
- Content Discovery
- Search
---
