MediaPortal-Iptv-Channels is x64 IPTV plugin for MediaPortal TV Server application.

Main features:
- http server
- supports various formats (MPEG-DASH, HLS, MPEG-TS, MPEG-PS, etc.)
- realtime conversion of input format to MEPG-TS stream compatible with MediaPortal TV Server by various methods (Internal TS Muxer, FFMPEG, VLC)
- internal MPEG-TS muxer: custom stream/quality selection, subtitle format(WEBVTT, WVTT, TTML) conversion to DVB format
- streaming server: allows to share single source stream to multiple clients
- media server: caching of adaptive streaming manifests/segments (DASH, HLS), manifest altering, DRM removement
- external provider plugin support: for IPTV sources where active code is needed, IPTV channels management, automatic corresponding TV Server Channel creation, EPG support
- DRM: supports Widevine, PlayReady and ClearKey clients (own device license required)
- SSDP server: M-SEARCH device 'urn:team-mediaportal.com:device:IptvChannels:1'
- mDNS server: for DVB-I registry/service list search in local Multicast DNS
- included provider plugins: DVB-I, Multisource, Youtube
  
