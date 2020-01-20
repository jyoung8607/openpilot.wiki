# Everything You Ever Wanted to Know About Volkswagen Family Harnesses For Comma AI openpilot, But Were Afraid to Ask

- [OMG This Page Is Long, Just Tell Me What To Buy](#TLDR)
- [What's a DevKit?](#DevKit)
  - [EON](#EON)
  - [Comma Two](#CommaTwo)
  - [FrEON](#FrEON)
- [What's a Panda?](#Panda)
  - [White Panda](#WhitePanda)
  - [Grey Panda](#GreyPanda)
  - [Black Panda](#BlackPanda)
- [Where Do I Plug This Thing Into My Car?](#Integrations)
  - [Driver Assistance Camera Integration (R242)](#R242)
  - [Gateway Integration (J533)](#J533)
- [What Should I Do?](#Options)

***

# OMG This Page Is Long, Just Tell Me What To Buy<a name="TLDR"></a>

**As of mid-January 2020:** If your car has factory Lane Assist, go to [Comma's Shop](https://shop.comma.ai/) and buy the following:

1. Comma Two DevKit
2. Add the Car Harness option
3. In the vehicle choice drop-down, choose "Development Harness"

And assemble the Development Harness yourself using the instructions in [Comma's Wiki for Volkswagen](https://community.comma.ai/wiki/index.php/Volkswagen#Integration_at_R242_Camera).

If you're afraid of assembling it yourself, buy one from jyoung8607 on Discord (you'll still need to buy the Development Harness to get the other components). Or, check back in a few weeks to see if Comma has made one available through their official shop yet.

If your car doesn't have Lane Assist, or you intend to buy or build using older versions of the hardware, unfortunately you'll need to keep reading.

# What's a DevKit?<a name="DevKit"></a>

Comma AI DevKits are hardware appliances specially designed to support development of assisted driving software, usually but not necessarily Comma AI's open-source openpilot project. They're built using a combination of certain modified smartphone hardware along with mounting and cooling solutions.

# EON<a name="EON"></a>

EON is Comma AI's second-gen DevKit, and the minimum needed to run current versions of openpilot. It does its job quite well, but must not be left in direct sun, lacks night-time driver monitoring, and requires an external Panda device to integrate to the car.

EON is not recommended for new installations. Unofficially, Comma have signaled intent to support EON (when used with Black Panda) long-term but not forever, close to the point openpilot exits Alpha/Beta and becomes a "1.0" product. This is probably more than a year away.

# Comma Two<a name="CommaTwo"></a>

Comma Two is Comma's third-gen DevKit. It's similar to an EON, but includes an improved mounting solution, much quieter cooling, much improved heat tolerance (due to the battery being removed), and night-time driver monitoring to avoid the need for steering wheel touches at night. It also has the hardware equivalent of Black Panda built-in with its high-precision GPS and automotive-grade safety design.

Comma Two is recommended for new installations. Unofficially, Comma have signaled intent to support Comma Two all the way through openpilot's development to a "1.0" product that would no longer be considered Alpha/Beta software.

# FrEON<a name="FrEON"></a>

FrEON is Discord community slang for a Free / open source EON. It's possible (but not particularly easy or convenient) to build the hardware equivalent of an EON yourself, starting from the _exact same_ smartphone Comma uses, and building your own mounting and cooling solution. It _will not work_ on any random smartphone. Active cooling is _not optional_.

FrEONs are not recommended for new installations for the same reason EONs aren't: they are both superseded by Comma Two.

# What's a Panda?<a name="Panda"></a>

Panda is the name for Comma's intelligent CAN bus hardware. Each Panda has support for three or four separate CAN buses and a STM32 microcontroller that implements Comma AI's safety model.

## White Panda<a name="WhitePanda"></a>

White Panda is Comma's first-gen Panda hardware. It's the cheapest, and it has built-in WiFi support that's useful for certain development purposes (but not for actually driving the car).

White Panda is still sold from Comma's shop, but isn't recommended for new installations. It lacks high-precision GPS hardware, and Comma have announced plans to require high-precision GPS in the next major version of openpilot. It also lacks the relay hardware needed to meet true automotive-grade safety requirements.

White Panda can really only be integrated at the gateway. It's too large to hide under the camera cover.

## Grey Panda<a name="GreyPanda"></a>

Grey Panda is Comma's second-gen Panda hardware. It lacks built-in WiFi (but that was never used for driving) but it has a high-precision GPS receiver, much better than what's built into the DevKit/phone. High-precision GPS will be required for upcoming versions of openpilot.

Grey Panda is still sold from Comma's shop, but isn't recommended for new installations. The external GPS antenna setup is somewhat cumbersome, and it lacks the relay hardware needed to meet true automotive-grade safety requirements.

Grey Panda can really only be integrated at the gateway. It's too large to hide under the camera cover.

## Black Panda<a name="BlackPanda"></a>

Black Panda is Comma's third-gen Panda hardware. It lacks built-in WiFi (but that was never used for driving) but it has a high-precision GPS receiver, equivalent to that in Grey Panda, but it has an integral GPS antenna. It's much more compact and easier to install than Grey Panda. Together with Car Harness, it uses an external physical relay to integrate into the car. If openpilot isn't working or encounters an error while driving, this ensures passive instant failure back to the car's factory condition, so that all factory FCW/AEB features continue working at all times.

Black Panda is recommended for anyone who plans to use an EON DevKit that needs an external Panda. However, the EON itself is not current generation hardware, and it's not recommended to purchase new EONs now that Comma Two is available.

The Comma Two DevKit is recommended for all new installations. Comma Two users don't need to purchase a separate Black Panda; it has the hardware equivalent of a Black Panda and high-precision GPS receiver/antenna built directly into the DevKit. You'll still need the Car Harness part.

Black Panda and Comma Two can be integrated at the camera today, and can be integrated at the gateway in the future.

# Where Do I Plug This Thing Into My Car?<a name="Integrations"></a>

## Driver Assistance Camera Integration (R242)<a name="R242"></a>

Plugs in at the top center of the windshield, at the Driver Assistance camera that provides factory Lane Assist, High Beam Assist, and Traffic Sign Recognition duties (depending on market). Works just like every other camera integration on Hondas and Toyotas and the like.

- Officially supported by Comma
- Allows lateral control of the car by OP
- Longitudinal control always requires factory ACC, will never allow OP longitudinal control
- Requires Black Panda or Comma Two

If your car doesn't have a camera from the factory, you cannot integrate this way. The vehicle side of the wiring harness won't be there at all. Integrate at J533 instead.

**Volkswagen "Car Harness" for Black Panda or Comma Two:**

![](http://ccxtips.net/~jyoung/vwvortex/r242-harness.jpg)

## Gateway Integration (J533)<a name="J533"></a>

Plugs in inside the dash, just above the steering column in the driver's footwell. Not very difficult, but does require a Torx screwdriver.

- Not officially supported by Comma at this time; you have to run the VW community fork
- Allows lateral control of the car by OP
- Longitudinal control currently requires factory ACC, in the future we plan to support OP longitudinal control
- Allows use of White or Grey Panda, and in the future will allow use of Black Panda and Comma Two

This is the only way to integrate if you don't have a Driver Assistance camera. It's also the only way we can support OP longitudinal control features in the future.

**J533 Integration Harness (White Panda/Grey Panda Only)**

![](http://ccxtips.net/~jyoung/vwvortex/j533-harness.jpg)

**Where To Find The J533 Gateway**

![](http://ccxtips.net/~jyoung/vwvortex/j533-location.png)

![](http://ccxtips.net/~jyoung/vwvortex/j533-harness-install-location.jpg)

# What Should I Do?<a name="Options"></a>

Answers current as of mid-January 2020 when Comma has not yet introduced an official Volkswagen R242 harness in their store. If and when that joyous day comes to pass, the decision tree here will get dramatically simpler. At this time, we expect J533 harnesses will always be community or self made.

- If you have Lane Assist and you want to buy the most future-proof gear as a turn key solution:
  - Integrate at the camera for now
  - In the future, longitudinal control might be added later by trading out just the wiring harness
  - If you have patience:
    - Check back in a few weeks to see if Comma have introduced their official R242 harness yet
    - When it becomes available, buy that with a Comma Two
  - If you are very impatient:
    - Buy a Comma Two
    - Add the Car Harness option with the Development Harness, contact jyoung8607 to buy a VW adapter
- If you don't have Lane Assist:
  - Integrate at the gateway (you have no choice)
  - If you have patience:
    - Check back in a few weeks to see if the community built J533 Black Panda / Comma Two harnesses are available
  - If you are very impatient:
    - See "looking to save a little money" below
- If you're looking to save a little money and willing to start with hardware that may be obsolete in 1-2 years:
  - Start with an EON, which offers many (but not all) the features of the Comma Two
  - Start with a White or Grey Panda
  - Integrate at the gateway
  - Consider checking in Discord #for-sale for used gear, because a lot of owners have upgraded over time
- If you are a technically skilled masochist with little money but plenty of time:
  - Build a FrEON
  - Get a White Panda
  - Integrate at J533