DUSK RUN - website version

 - Put this whole folder on any https static host (for example, drag it onto https://app.netlify.com/drop).
   No Firebase or Google login is needed.
 - When you update, keep the same domain and change VERSION in sw.js, so players keep their data.
 - Battle online: START joins an open room; the match begins after 20 seconds. To play with friends,
   press "Invite friends" and share the code.
 - Multiplayer needs internet. It connects through the free public MQTT relay servers (EMQX, HiveMQ); if that is down or
   busy, or a network blocks it, joining may fail.
 - Car model: "Car Concept" by Eric Chadwick, CC BY 4.0 (keep the credit in the menu).
