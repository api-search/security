---
api_specs:
- filename: soundstat-genres-api-openapi.yml
  format: yaml
  label: SoundStat Genres API
  slug: soundstat-genres-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/soundstat/openapi/soundstat-genres-api-openapi.yml
- filename: soundstat-recommendations-api-openapi.yml
  format: yaml
  label: SoundStat Recommendations API
  slug: soundstat-recommendations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/soundstat/openapi/soundstat-recommendations-api-openapi.yml
- filename: soundstat-stats-api-openapi.yml
  format: yaml
  label: SoundStat Stats API
  slug: soundstat-stats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/soundstat/openapi/soundstat-stats-api-openapi.yml
- filename: soundstat-track-api-openapi.yml
  format: yaml
  label: SoundStat Track API
  slug: soundstat-track-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/soundstat/openapi/soundstat-track-api-openapi.yml
- filename: soundstat-tracks-api-openapi.yml
  format: yaml
  label: SoundStat Tracks API
  slug: soundstat-tracks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/soundstat/openapi/soundstat-tracks-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issuewild "letsencrypt.org"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: soundstat.info
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  3 21:56:52 2027 GMT
  host: soundstat.info
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: SoundStat Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for SoundStat, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: SoundStat
provider_slug: soundstat
slug: soundstat-domain-security
source_filename: soundstat-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: soundstat.info\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  3 21:56:52 2027 GMT\n  hsts: false\ndomains:\n- domain: soundstat.info\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issuewild \"letsencrypt.org\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/soundstat/security/soundstat-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Music
- Audio Analysis
- Audio Features
- Recommendations
- Track Analysis
- Spotify Alternative
---
