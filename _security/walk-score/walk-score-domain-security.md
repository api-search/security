---
api_specs:
- filename: walk-score-cities-api-openapi.yml
  format: yaml
  label: Walk Score Cities API
  slug: walk-score-cities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/walk-score/openapi/walk-score-cities-api-openapi.yml
- filename: walk-score-routes-api-openapi.yml
  format: yaml
  label: Walk Score Routes API
  slug: walk-score-routes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/walk-score/openapi/walk-score-routes-api-openapi.yml
- filename: walk-score-scores-api-openapi.yml
  format: yaml
  label: Walk Score Scores API
  slug: walk-score-scores-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/walk-score/openapi/walk-score-scores-api-openapi.yml
- filename: walk-score-stops-api-openapi.yml
  format: yaml
  label: Walk Score Stops API
  slug: walk-score-stops-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/walk-score/openapi/walk-score-stops-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: walkscore.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - facebook
  - google
hosts:
- cert_expires: Jun 30 05:06:18 2027 GMT
  host: www.walkscore.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
- cert_expires: Jan 29 01:07:26 2027 GMT
  host: transit.walkscore.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan  7 02:11:13 2027 GMT
  host: api.walkscore.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Walk Score Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Walk Score, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.2); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Walk Score
provider_slug: walk-score
slug: walk-score-domain-security
source_filename: walk-score-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.walkscore.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Jun 30 05:06:18 2027 GMT\n  hsts: false\n- host: transit.walkscore.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 29 01:07:26 2027 GMT\n  hsts: false\n- host: api.walkscore.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan  7 02:11:13 2027 GMT\n  hsts: false\ndomains:\n- domain: walkscore.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - facebook\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/walk-score/security/walk-score-domain-security.yml
summary_line: TLSv1.2 · DMARC
tags:
- Walkability
- Transit
- Bikeability
- Location
- Real Estate
- Urban Planning
- Transportation
---
