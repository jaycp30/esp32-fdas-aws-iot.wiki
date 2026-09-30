# ESP32 FDAS Remote Annunciator: wiki

A **supplementary** remote annunciator for a fire alarm (FDAS) panel. An ESP32 input module
reads the panel's zone relay contacts and reports zone states through AWS IoT Core to a web app.
It is **not a life-safety device**: the fire panel remains the alarm system.

## Guides

- [AWS IoT Device Enrollment (by hand)](AWS-IoT-Device-Enrollment): how a board gets its identity,
  certificate and permissions in AWS IoT Core, and how it connects. Every step uses the AWS CLI and
  `openssl`.

## In the repository

- [README](https://github.com/jaycp30/esp32-fdas-aws-iot#readme): overview, deploying, and the
  AWS running cost.
- [`docs/mqtt-contract.md`](https://github.com/jaycp30/esp32-fdas-aws-iot/blob/main/docs/mqtt-contract.md):
  what the board publishes, and the safety rules every consumer follows.
- [`infra/iot-input-device.yaml`](https://github.com/jaycp30/esp32-fdas-aws-iot/blob/main/infra/iot-input-device.yaml):
  CloudFormation for a board's AWS IoT identity.
