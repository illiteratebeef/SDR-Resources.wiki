Here is some information on how digital modes work as well as some pros and cons of the different digital modes based on my experiences.


# What is a digital radio mode?

This is radio or system that doesn't turn your voice into analog radio waves, but uses an audio codec to create a digital representation of your voice and sends that data over radio along with other digital data like callsign, radio ID, GPS coordinates, what you're wanting to connect to, text messages, etc. This allows for data to be shown on your screen of who you're talking to, and also increases the range of your radios by the audio still being intelligible much further away. It's only sending ones and zeroes instead of analog values, so is much easier for a radio to hear and decode at large distances. It's also easy to get this data sent out over the internet to increase your range even further.



# How would one use digital radio modes?

If you buy a digital radio and an [MMDVM hotspot](https://www.ebay.com/itm/174094509706), you can connect your radio to virtual repeaters over the internet. These virtual repeaters are mostly used by other people with MMDVM devices, but sometimes are linked to big physical repeaters on mountaintops. Accessing these virtual repeaters is also possible by connecting to the digital mountaintop repeaters, and you can usually tell the repeater to connect to specific virtual repeaters. Some modes are cross-compatible with other modes *when used with an MMDVM* but not on normal repeaters. YSF has the most compatibility, but DMR also works with a couple different compatibility modes.

**You should check repeaterbook to see what digital modes are used near you before deciding on a digital mode.** You may decide on a different mode, but it's nice to be able to use local community resources.

# What is an MMDVM hotspot?
https://www.youtube.com/watch?v=roQUsBoxbKw
A hotspot is a raspberry Pi single board computer that connects to your internet over wifi or ethernet that has a 'hat' or secondary circuit board on top that has a low-power radio transmitter. These systems run a linux distro called [pi-star](https://www.pistar.uk/) that connects to digital radio networks and transmits data from the internet to your radio and receives data from your radio to send to the internet. It's basically a 60mw digital-only repeater that you can configure as you please. You can have multiple modes running at once, or have certain modes translated to other modes so that you don't have to buy one of every kind of radio.


## DMR

DMR is historically a mostly commercial digital mode.  Chinese manufacturers are now making cheap DMR radios that are getting more well-rounded and adding amateur-specific features. These radios are still kinda janky and a lot of parts of DMR require dicking around a bunch to get things working.

###  Setup
 You need to [sign up online](https://www.radioid.net/register) with your callsign to get a DMR ID. This ID goes in your radio and hotspot. This is a workaround to get the 100k+ registered amateurs to all have unique identifiers that work with the original DMR spec which only expects 10-200 radios. Once you have your DMR ID in your radios and hotspots, you're ready to go. Sort of.

### Programming 
Programming DMR radios SUUUUUUUUUUUUUUCKS. Programming one from scratch sucks total ass. I took a roadtrip through a few states and it took me about 12 hours to get everything programmed. The radio is usually useless until programmed and the programming method is like a multi-sheet spreadsheet with lots of referencing to other types of data.

First thing you should do is find someone near you, either by googling or talking to local hams at club meetings, and finding a DMR codeplug pre-made for your radio in your area. Once you have a working radio, you can start messing around with the codeplug and add/remove repeaters as needed. Repeaterbook is the only easy source to search for DMR repeaters in your area or in an area you'll be in. 

Depending on your radio, you may also want to program in the DMR ID database. This allows you to see a callsign, name, and city/state from anyone talking. Most newer radios support this, the database is more than 150k rows, so older radios usually can't me modded to allow this. Some radios also allow firmware modifications or alternate firmwares. These can add tons of features (some that can break stuff) but it's fun if you're the tinkery type.

### DMR talkgroups (what is there to hear out there?)
DMR talkgroups are the virtual repeaters I mentioned earlier, and they are many and varied. There are lots of general chat/ragchew TGs, some more specific ones like weather/emergency response, 4x4 groups, some based on other hobbies, etc. DMR can be like the wild west since the radios can be so cheap. There's lots of bad habits on display and the system that allows the linking (Brandmeister) is volunteer-run and very overworked, so there's very little support.


## Yaesu System Fusion (YSF, C4FM, etc)

Yaesu radios are generally more expensive and regarded as better put together. This isn't always true, but YSF is widely used in my area and they give good deals to local clubs to get more repeaters out in the wild. YSF is made for amateur radio so there's no workarounds like DMR to adapt it to our use. Radios with GPS will show you how far away (by distance, miles) other people are when you're talking to them.

###  Setup
When you turn the radio on, you put in your callsign. That's it. YSF doesn't have a central registry like DMR, you just put your callsign in your radio along with a couple characters for IRL name or radio used.


### Programming 
Because these radios are amateur-specific, they allow from panel programming and VFO. You don't *need* to program a radio with a computer, but I find it easier. Using RTSystems software is very good for amateur-specific radios and allows you to export and import from CSV (repeaterbook) so you don't have to manually do everything. The radio can be set to automatically switch between analog and digital modes, so there's no specific setting needed for digital repeaters. Most mountaintop YSF repeaters also allow analog fallback use, so they can be used without a YSF radio.

Most mid-high tier radios also allow you to connect your radio to a computer over USB to turn it into a small repeater (portable digital node mode). You need to [register your radio](https://www.yaesu.com/jp/en/wires-x/regist/index.php) in order to use this mode, and it can take a few days to a week to get it going. 

Yaesu mobile radios have different memories for the A- and B-bands. This can be both nice (switching band to scan a different set of memories) or a pain in the ass (wanting to listen to two different stations in your memories means you have to program all memories to both bands).

### YSF reflectors (what is there to hear out there?)
YSF has multiple levels of things you can connect to. You can use YSF on simplex or duplex between two radios without internet. When a radio is connected to the internet through a usb cable and Yaesu's software, you can see a full lost of all nodes (radios running the software and smaller repeaters that only allow limited connections) and rooms (very large spaces allowing many more connections). Connecting to nodes is like going to simplex with the radio on the other side. Connecting to rooms is a bunch of radios/repeaters all connected together.

YSF is very popular in Japan and other east-Asian countries. There are still some US general calling rooms, but it's mostly used by connecting to local repeater nodes or rooms. You need to check repeaters for nets, how busy they are in general, and if they have any people with similar hobbies to talk about. I don't really see anything like the 4x4 groups or things like that in YSF.

## D-Star (also shows as D*Star)

This is a lesser-used mode by mostly Kenwood and Icom radios. This is also big in Japan and has very little US/English-language use. There are some parts that are amazing enhancements to digital radios, and some that are stupid and archaic.


###  Setup
You need to [register your radio](https://regist.dstargateway.org/instructions/) with a local mountaintop repeater. This can be a huge pain if the repeater owner isn't responsive or you don't have any repeaters near you. This is required so that if someone sends you a message when you're not active on another repeater, it'll go to your 'home' repeater so you'll hopefully see it when you come back online. This took me a couple weeks and a bunch of emails to a bunch of people to try to get my radio set up.

### Programming 
Programming on D-star is by far the easiest. In the programming software you choose (or RTSystems for compatibility across radios) you just download the latest repeater listings. Most radios only pull digital-repeaters, but some newer ones will pull all analog repeaters too. Then, when you get a GPS location on the radio, it'll show you what repeaters are closest to you.

### d-star reflectors (what is there to hear out there?)
It's a bit harder to find what reflectors to connect to than the other modes. Mountaintop repeaters are usually auto-connected to their assigned reflector number, though you can ask it to connect to any reflector you want. They're named like YSF000(A/B/C) and you have to remember what numbers go to what. The A/B/C part can be multiple repeaters connected together by the same owner but on different bands. There are some 1.2ghz radios that use d-star and can do some pretty cool (comparatively) high bandwidth data transfer between radios.
