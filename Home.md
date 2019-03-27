# Welcome to the BTCBase wiki!

# Intro
Blockstream Satellite beams down Bitcoin data and messages that users broadcast via the Satellite API. Some of the most populated areas of the world can now receive this data - for free. It's possible to run a Bitcoin node strictly off of the Satellite broadcast, but it requires some technical knowledge and extra hardware to receive the satellite signal. 

What I've put together is a way to locally rebroadcast the Blockstream Satellite blockchain data and API data over a high-powered WiFi access point, and I've codenamed it "BTCBase" (mostly because "local satellite receive block rebroadcast thingie" is too much). This way anyone with a laptop, desktop, or smartphone can not only receive the new blocks received via Satellite, they can also complete an initial block download and sync from scratch. We can serve Bitcoin Core source code or binaries, and ABCore APKs via the access point too in case users don't have them installed already. We can also receive new source code and binaries from our Blockstream Satellite backhaul.

# Installation Steps
1. Setup Blockstream Satellite Receiver (Software & Hardware)
2. Align the satellite dish
3. Install Bitcoin FIBRE
4. Setup the WiFi access point
5. Setup connection sharing
6. Setup Esplora 
7. Setup Nginx 