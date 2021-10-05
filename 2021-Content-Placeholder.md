# Fingerprinting Help

* Data needed
  * Comma devices: dongle ID, share device with me or VIN + UDS FP data
  * Third-party or DIY: VIN + UDS FP data

# Branch Retirement

jyoung8607/openpilot mqb-fpv2-temp (openpilot 0.8.9)

jyoung8607/openpilot release2 (openpilot 0.7.9)
* Need to backport UDS FP code to help migration

* Reti

## C2 or EON/BP migration path
* Make discounted J533 harnesses available for users with OG design BP/C2 J533 harnesses

## OP3T or white/grey panda migration path

# Volkswagen Family Platform Support

## Fully Supported

MQB
* working on openpilot longitudinal

## Community Supported

PQ25/PQ36/NMS with gen3 EPS (with 6 minute timebomb, work in progress)
NSF (no timebomb)

## Potential Future Support

MQBevo (will require C3 and Red Panda due to CAN-FD)
MLB (indications we may be able to support these, not including MLBEvo)
MEB (maybe lateral control, probably also CAN-FD)

## Not Supported

* MLBEvo
* Phaeton (hydraulic PS)
* Touareg T1 (hydraulic PS)
