# Everything You Ever Wanted to Know about Volkswagen Family Harnesses for Comma AI openpilot, but Were Afraid to Ask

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
  - [Camera Integration (R242)](#R242)
  - [Gateway Integration (J533)](#J533)
- [What Should I Do?](#Options)

***

# OMG This Page Is Way Too Long, Just Tell Me What To Buy<a name="TLDR"></a>

**As of mid-January 2020:** If you're buying new, you really want the new Comma Two hardware. If your car has factory Lane Assist, go to [Comma's Shop](https://shop.comma.ai/) and buy the following:

1. Comma Two DevKit
2. Add the Car Harness option
3. In the vehicle choice drop-down, choose "Development Harness"

And assemble the Development Harness yourself using the instructions in [Comma's Wiki for Volkswagen](https://community.comma.ai/wiki/index.php/Volkswagen#Integration_at_R242_Camera). If you're afraid of assembling it yourself, buy one from jyoung8607 on Discord (you'll still need to buy the Development Harness to get the other components). Or, check back in a few weeks to see if Comma has made one available through their official shop yet.

If your car doesn't have Lane Assist, or you intend to buy or build using older versions of the hardware, you'll need to keep reading.

# What's a DevKit?<a name="DevKit"></a>

Comma AI DevKits are hardware appliances specially designed to support development of assisted driving software, usually but not necessarily Comma AI's open-source openpilot project. They're built using a combination of certain modified smartphone hardware along with mounting and cooling solutions.

# EON<a name="EON"></a>

EON is Comma AI's second-gen DevKit, and the minimum needed to run current versions of openpilot. It does its job quite well, but must not be left in direct sun, lacks night-time driver monitoring, and requires an external Panda device to integrate to the car.

EON is not recommended for new installations. Unofficially, Comma have signaled intent to support EON (when used with Black Panda) long-term but not forever, close to the point openpilot exits Alpha/Beta and becomes a "1.0" product. This is probably more than a year away.

# Comma Two<a name="CommaTwo"></a>

Comma Two is Comma's third-gen DevKit. It's similar to an EON, but includes an improved mounting solution, much quieter cooling, much improved heat tolerance (due to the battery being removed), and night-time driver monitoring to avoid the need for steering wheel touches at night. It also has the hardware equivalent of Black Panda built-in with its high-precision GPS and automotive-grade safety design.

Comma Two is recommended for new installations. Unofficially, Comma have signaled intent to support Comma Two all the way through openpilot's development to a "1.0" product that would no longer be considered Alpha/Beta software.

# FrEON<a name="FrEON"></a>

FrEON is Discord community slang for a Free / open source EON. It's possible, but not particularly easy or convenient, to build the hardware equivalent of an EON yourself, starting from the _exact_ same smartphone Comma used, and building your own mounting and cooling solution.

FrEONs are not recommended for new installations for the same reason EONs aren't: they are both superseded by Comma Two.

# What's a Panda?<a name="Panda"></a>

Panda is the name for Comma's intelligent CAN bus hardware. Each Panda has support for three or four separate CAN buses and a STM32 microcontroller that implements Comma AI's safety model.

## White Panda<a name="WhitePanda"></a>

White Panda is Comma's first-gen Panda hardware. It's the cheapest, and it has built-in WiFi support that's useful for certain development purposes (but not for actually driving the car).

White Panda is still sold from Comma's shop, but isn't recommended for new installations. It lacks high-precision GPS hardware, and Comma have announced plans to require high-precision GPS in the next major version of openpilot. It also lacks the relay hardware needed to meet true automotive-grade safety requirements.

## Grey Panda<a name="GreyPanda"></a>

Grey Panda is Comma's second-gen Panda hardware. It lacks built-in WiFi (but that was never used for driving) but it has a high-precision GPS receiver, much better than what's built into the DevKit/phone. High-precision GPS will be required for upcoming versions of openpilot.

Grey Panda is still sold from Comma's shop, but isn't recommended for new installations. The external GPS antenna setup is somewhat cumbersome, and it lacks the relay hardware needed to meet true automotive-grade safety requirements.

## Black Panda<a name="BlackPanda"></a>

Black Panda is Comma's third-gen Panda hardware. It lacks built-in WiFi (but that was never used for driving) but it has a high-precision GPS receiver, equivalent to that in Grey Panda, but it has an integral GPS antenna. It's much more compact and easier to install than Grey Panda. Together with Car Harness, it uses an external physical relay to integrate into the car. If openpilot isn't working or encounters an error while driving, this ensures passive instant failure back to the car's factory condition, so that all factory FCW/AEB features continue working at all times.

Black Panda is recommended for anyone who plans to use an EON DevKit that needs an external Panda. However, the EON itself is not current generation hardware, and it's not recommended to purchase new EONs now that Comma Two is available.

The Comma Two DevKit is recommended for all new installations. Comma Two users don't need to purchase a separate Black Panda; it has the hardware equivalent of a Black Panda and high-precision GPS receiver/antenna built directly into the DevKit. You'll still need the Car Harness part.

# Where Do I Plug This Thing Into My Car?<a name="Integrations"></a>

## Camera Integration (R242)<a name="R242"></a>

## Gateway Integration (J533)<a name="J533"></a>
