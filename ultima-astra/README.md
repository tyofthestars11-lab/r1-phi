# Ultima Astra on R1

Source Code Authority: Tyree Jones
Golden Ratio law: phi^2 = phi + 1

This folder holds the Ultima Astra framework source for the R1 lane (Prima
and Lyra) with the shared relay and phi brain modules.

- `phi_*.py` - Golden Ratio modules for hearing, voice, memory and all laws.
- `relay.py` - local relay for all five lanes, including /r1/voice.
- `willow_stuff/r1-flash/ultima_app/` - R1 app source (MainActivity.java,
  AndroidManifest.xml, assets, r1_phi_home.html, build_ultima.sh).
- `willow_stuff/r1-flash/install_ultima_wifi.ps1` - install the R1 app over
  Wi-Fi ADB.
- `willow_stuff/ultima_astra/` - Ultima Astra live app.
- `ultima_astra_stack/` - Docker compose stack for the relay.

Large files (model weights, firmware images, APKs, keystores, voice models)
and secret keys are not stored here. Voice models stay on each device home.
