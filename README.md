# sing-box MT: loopback
Apple killed LocalDevVPN for being too much like StosVPN (since that's exactly what it was). Here's a replacement using [sing-box MT](https://apps.apple.com/us/app/sing-box-mt/id6785326793), a genuine proxy app.

Download sing-box MT from [here](https://github.com/CelloSerenity/sing-box-MT-loopback/releases/download/profile/local.json), then press [here](https://intradeus.github.io/http-protocol-redirector?r=sing-box://import-remote-profile?url=https://raw.githubusercontent.com/CelloSerenity/sing-box-MT-loopback/refs/heads/main/local.json%23Loopback) to install the profile.

Make sure "Loopback" is selected, then press "Play" icon to start the tunnel and refresh/JIT/install as normal.

Note for people that use Tailscale, with some additional configuration sing-box MT is fully capable with connecting to Tailscale at the same time so you no longer have to switch tunnels. Have fun with that.
