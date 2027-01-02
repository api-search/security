---
api_specs:
- filename: musicbrainz-areas-api-openapi.yml
  format: yaml
  label: MusicBrainz Areas API
  slug: musicbrainz-areas-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/musicbrainz/openapi/musicbrainz-areas-api-openapi.yml
- filename: musicbrainz-artists-api-openapi.yml
  format: yaml
  label: MusicBrainz Artists API
  slug: musicbrainz-artists-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/musicbrainz/openapi/musicbrainz-artists-api-openapi.yml
- filename: musicbrainz-collections-api-openapi.yml
  format: yaml
  label: MusicBrainz Collections API
  slug: musicbrainz-collections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/musicbrainz/openapi/musicbrainz-collections-api-openapi.yml
- filename: musicbrainz-events-api-openapi.yml
  format: yaml
  label: MusicBrainz Events API
  slug: musicbrainz-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/musicbrainz/openapi/musicbrainz-events-api-openapi.yml
- filename: musicbrainz-genres-api-openapi.yml
  format: yaml
  label: MusicBrainz Genres API
  slug: musicbrainz-genres-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/musicbrainz/openapi/musicbrainz-genres-api-openapi.yml
- filename: musicbrainz-identifiers-api-openapi.yml
  format: yaml
  label: MusicBrainz Identifiers API
  slug: musicbrainz-identifiers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/musicbrainz/openapi/musicbrainz-identifiers-api-openapi.yml
- filename: musicbrainz-instruments-api-openapi.yml
  format: yaml
  label: MusicBrainz Instruments API
  slug: musicbrainz-instruments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/musicbrainz/openapi/musicbrainz-instruments-api-openapi.yml
- filename: musicbrainz-labels-api-openapi.yml
  format: yaml
  label: MusicBrainz Labels API
  slug: musicbrainz-labels-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/musicbrainz/openapi/musicbrainz-labels-api-openapi.yml
- filename: musicbrainz-places-api-openapi.yml
  format: yaml
  label: MusicBrainz Places API
  slug: musicbrainz-places-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/musicbrainz/openapi/musicbrainz-places-api-openapi.yml
- filename: musicbrainz-recordings-api-openapi.yml
  format: yaml
  label: MusicBrainz Recordings API
  slug: musicbrainz-recordings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/musicbrainz/openapi/musicbrainz-recordings-api-openapi.yml
- filename: musicbrainz-release-groups-api-openapi.yml
  format: yaml
  label: MusicBrainz Release Groups API
  slug: musicbrainz-release-groups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/musicbrainz/openapi/musicbrainz-release-groups-api-openapi.yml
- filename: musicbrainz-releases-api-openapi.yml
  format: yaml
  label: MusicBrainz Releases API
  slug: musicbrainz-releases-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/musicbrainz/openapi/musicbrainz-releases-api-openapi.yml
- filename: musicbrainz-series-api-openapi.yml
  format: yaml
  label: MusicBrainz Series API
  slug: musicbrainz-series-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/musicbrainz/openapi/musicbrainz-series-api-openapi.yml
- filename: musicbrainz-submission-api-openapi.yml
  format: yaml
  label: MusicBrainz Submission API
  slug: musicbrainz-submission-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/musicbrainz/openapi/musicbrainz-submission-api-openapi.yml
- filename: musicbrainz-urls-api-openapi.yml
  format: yaml
  label: MusicBrainz URLs API
  slug: musicbrainz-urls-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/musicbrainz/openapi/musicbrainz-urls-api-openapi.yml
- filename: musicbrainz-works-api-openapi.yml
  format: yaml
  label: MusicBrainz Works API
  slug: musicbrainz-works-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/musicbrainz/openapi/musicbrainz-works-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "comodoca.com"
  - 0 issuewild "sectigo.com"
  - 0 issue "sectigo.com"
  - 0 issue "letsencrypt.org"
  - 0 issuewild "digicert.com"
  - 0 issue "digicert.com"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: musicbrainz.org
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Apr  7 23:59:59 2027 GMT
  host: musicbrainz.org
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Apr  7 23:59:59 2027 GMT
  host: beta.musicbrainz.org
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: MusicBrainz Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for MusicBrainz, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: MusicBrainz
provider_slug: musicbrainz
slug: musicbrainz-domain-security
source_filename: musicbrainz-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: musicbrainz.org\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr  7 23:59:59 2027 GMT\n  hsts: false\n- host: beta.musicbrainz.org\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr  7 23:59:59 2027 GMT\n  hsts: false\ndomains:\n- domain: musicbrainz.org\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"comodoca.com\"\n  - 0 issuewild \"sectigo.com\"\n  - 0 issue \"sectigo.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issuewild \"digicert.com\"\n  - 0 issue \"digicert.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/musicbrainz/security/musicbrainz-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Music
- Metadata
- Encyclopedia
- Open Data
- Catalog
- Identifiers
- ISRC
- ISWC
- MBID
- DiscID
- Artists
- Releases
- Recording
- Works
- Labels
- Cover Art
- Open Source
- Non-Profit
---
