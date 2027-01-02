---
api_specs:
- filename: spotify-albums-api-openapi.yml
  format: yaml
  label: Spotify Albums API
  slug: spotify-albums-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spotify/openapi/spotify-albums-api-openapi.yml
- filename: spotify-artists-api-openapi.yml
  format: yaml
  label: Spotify Artists API
  slug: spotify-artists-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spotify/openapi/spotify-artists-api-openapi.yml
- filename: spotify-audiobooks-api-openapi.yml
  format: yaml
  label: Spotify Audiobooks API
  slug: spotify-audiobooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spotify/openapi/spotify-audiobooks-api-openapi.yml
- filename: spotify-categories-api-openapi.yml
  format: yaml
  label: Spotify Categories API
  slug: spotify-categories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spotify/openapi/spotify-categories-api-openapi.yml
- filename: spotify-chapters-api-openapi.yml
  format: yaml
  label: Spotify Chapters API
  slug: spotify-chapters-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spotify/openapi/spotify-chapters-api-openapi.yml
- filename: spotify-episodes-api-openapi.yml
  format: yaml
  label: Spotify Episodes API
  slug: spotify-episodes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spotify/openapi/spotify-episodes-api-openapi.yml
- filename: spotify-genres-api-openapi.yml
  format: yaml
  label: Spotify Genres API
  slug: spotify-genres-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spotify/openapi/spotify-genres-api-openapi.yml
- filename: spotify-library-api-openapi.yml
  format: yaml
  label: Spotify Library API
  slug: spotify-library-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spotify/openapi/spotify-library-api-openapi.yml
- filename: spotify-markets-api-openapi.yml
  format: yaml
  label: Spotify Markets API
  slug: spotify-markets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spotify/openapi/spotify-markets-api-openapi.yml
- filename: spotify-player-api-openapi.yml
  format: yaml
  label: Spotify Player API
  slug: spotify-player-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spotify/openapi/spotify-player-api-openapi.yml
- filename: spotify-playlists-api-openapi.yml
  format: yaml
  label: Spotify Playlists API
  slug: spotify-playlists-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spotify/openapi/spotify-playlists-api-openapi.yml
- filename: spotify-search-api-openapi.yml
  format: yaml
  label: Spotify Search API
  slug: spotify-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spotify/openapi/spotify-search-api-openapi.yml
- filename: spotify-shows-api-openapi.yml
  format: yaml
  label: Spotify Shows API
  slug: spotify-shows-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spotify/openapi/spotify-shows-api-openapi.yml
- filename: spotify-tracks-api-openapi.yml
  format: yaml
  label: Spotify Tracks API
  slug: spotify-tracks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spotify/openapi/spotify-tracks-api-openapi.yml
- filename: spotify-users-api-openapi.yml
  format: yaml
  label: Spotify Users API
  slug: spotify-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spotify/openapi/spotify-users-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-12'
    published: false
  dnssec: false
  domain: spotify.com
  spf: true
hosts:
- cert_expires: Feb 28 10:07:46 2027 GMT
  host: www.spotify.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
- cert_expires: May 13 23:59:59 2027 GMT
  host: developer.spotify.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
- cert_expires: Jan 23 23:59:59 2027 GMT
  host: api.spotify.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Spotify Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Spotify, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Spotify
provider_slug: spotify
slug: spotify-domain-security
source_filename: spotify-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-12'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.spotify.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 28 10:07:46 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: developer.spotify.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 13 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.spotify.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 23 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: spotify.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-12'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/spotify/security/spotify-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Music
- Audio
- Streaming
- Podcasts
- Playlists
- Spotify
---
