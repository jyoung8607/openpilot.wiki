# What’s Next for the Community Volkswagen Port

It’s been a long, crazy ride since January of 2019, when Bugsy helped me get to “first torque” on my 2018 Golf R. I’m both a general Interweb plumber and a Volkswagen nerd, and the opportunity to work with leading-edge tech, right at the intersection of my two passions, has been a fantastic experience.

I now have the privilege of working with the Comma team more directly. They’re an insanely smart group of people and I’m still drinking from a firehose trying to keep up. Volkswagen support isn’t my primary focus, but you could say it’s my “20% project”. As for the rest… there’s epic stuff coming!

I never planned to have a community port forever. I always thought of my branch as Volkswagen beta-testing in preparation for upstream to Comma. There should come a point where MQB is finished and polished, and new users don’t have to install a custom fork to get up-and-running. It’s taken longer than I thought it would, but to borrow a phrase: “we’re in the endgame now”.

## Unofficial-Official MQB Support

Once the community port on 0.7.6 is confirmed solid with everyone that's using it today, I’ll update the older stock Comma code with our new work. It will depend on UDS/VIN fingerprinting, so 0.7.6 will run in the community for a while first. With that, we’ll be able to deliver a good out-of-the-box experience for new Comma Two users running Comma stock software and Comma-manufactured harnesses, and the existing community fork users can think about migrating to Comma stock or other repo of their choice. That’s my goal.

MQB vehicles will still be categorized under “community supported” in the README, and you’ll still need to set the Community Features switch before it’ll work. That’s not quite what I’d hoped for, but the decision makes sense for Comma’s mission: solving self-driving cars while delivering shippable intermediaries. For that we need to focus on a small set of vehicles, ones that give us more capabilities than we get from MQB today. That could change though, through more MQB technical development or through more customer demand. Tell a few hundred of your friends about openpilot on Volkswagen!

## Community MQB Support
I’m updating vw-community-devel to OP 0.7.6. I expect it will be the last OP release I merge for general use. I’ll backport a select few updates from OP 0.8, such as blindspot monitor radar blocking of lane changes. There will be several minor updates after that, while I work on UDS/VIN fingerprinting. Beyond that, I expect vw-community-devel will serve as a “long-term support” branch for those with older hardware that can’t or won’t migrate to 0.8 right away, and will continue largely untouched.

It’s something of a bittersweet moment for me, finishing a job I started 18 months ago but also the end of an era in my life. It doesn’t mean Volkswagen development is over; far from it. I’m still working on longitudinal control and other features I haven’t mentioned yet, and I'll make those available to play with on short-lived branches before they merge. But it’s time to take what we have, a solid foundation, and move it upstream to Comma where new users can use it easily. That also means our work is available to other fork maintainers if their feature-focus is more your style.

## PQ35/PQ46/NMS

I will continue to support these cars in community for the time being, up to OP 0.7.6 when I’m able. Beyond is TBD due to all the current PQ testers having older hardware. I would love to get PQ support upstream eventually, but we have to have *very* solid handling of the steering timeout first.

## Hardware and Harness Support

Anybody starting out new should be buying a Comma Two and a Car Harness, assuming they have factory Lane Assist. For cars without Lane Assist, I do have a harness design, but at this moment I don’t have anything to sell or publish. I’m happy to take names for a waitlist but I can’t give you a timeline.

Older EONs with Black Panda will be fully supported for quite some time. Car Harness requirements and restrictions are identical to Comma Two.

Users with White Pandas should stay on vw-community-devel until they’re able to upgrade. They aren’t supported in OP version 0.8 due to lack of high precision GPS. I know nobody likes to throw away working hardware, myself included, but trust me when I say you want HPGPS in your life for things that are coming.

Grey Pandas are still supported in 0.8, and could technically switch to stock once I’ve upstreamed some other work, but I won’t be able to upstream the Panda “Advanced Virtual Relay Technology” feature that lets the car keep functioning normally if OP isn’t running. I think that’s critical for both safety and convenience. I would recommend you keep running the community fork. Or, if someone wants to make their own fork of 0.8 with AVRT, I’ll be more than happy to point you to the Panda changes needed.

## What else?

Sell * -> Buy VW/Audi/SEAT/Škoda. Although I hear Subarus and Mazdas are okay. Maybe *some* FCA.

That's it. I'll still be around on Discord.

--jyoung8607