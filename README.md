# DMX Interface — ArtNet to DMX Converter

A Ethernet to DMX interface design to convert ArtNet to DMX physical output

I want an cheap version of DMX controller with high cost on the market

---

# Overview

## What does this project do?

Objective of the project is to convert ArtNet via Ethernet to DMX can go in lighting fixtures.
Project use ArtNet Protocol basics & DMX  Protocol

---

# BOM

[BOM.csv](BOM.csv)

BOM is available at end of README
---

# 3D

The case is designed to be 3d printable
The case can be print in classic 3d printer

## Case

![DMX Interface enclosure](Pictures/image-2.png)
![DMX Interface enclosure](Pictures/image-3.png)
![DMX Interface enclosure](Pictures/image-4.png)

---

# CAD Files

CAD Files in .step: 

![DMX Interface enclosure](https://cdn.hackclub.com/01a1bc5d-b88d-7a47-bc94-a93750c0ac9d/Capture%20d'%C3%A9cran%202026-11-08%20191309.png)
* [Bottom DMX Interface](cad/BottomDMXInterface.step)
* [DMX Interface Enclosure](cad/DMXInterface.step)
* [Assembly](cad\AssemblageDMXInterface.step)

---

# Electronic Design

## Schematic

![DMX Interface schematic](Pictures/scheme2.png)

---

# Firmware

```c
#include <SPI.h>
#include <Ethernet_Generic.h>
#include <EthernetUdp.h>
#include <ESP32DMX.h>

#define W5500_CS 5

#define DMX1_TX 2
#define DMX2_TX 4
#define DMX3_TX 21
#define DMX4_TX 33

#define ARTNET_PORT 6454
#define ARTNET_HEADER_SIZE 18
#define ARTNET_DMX 0x5000

byte mac[] = {
  0xDE, 0xAD, 0xBE, 0xEF, 0xFE, 0x01
};

IPAddress ip(192, 168, 1, 50);

EthernetUDP artnetUdp;

ESP32DMX dmx1;
ESP32DMX dmx2;
ESP32DMX dmx3;
ESP32DMX dmx4;

uint8_t universe0[512] = {0};
uint8_t universe1[512] = {0};
uint8_t universe2[512] = {0};
uint8_t universe3[512] = {0};

uint8_t packetBuffer[530];

void onDmxFrame(uint16_t universe, uint16_t length,
                uint8_t* data) {

  if (length > 512) length = 512;

  uint8_t* target = nullptr;
  ESP32DMX* output = nullptr;

  switch (universe) {
    case 0:
      target = universe0;
      output = &dmx1;
      break;

    case 1:
      target = universe1;
      output = &dmx2;
      break;

    case 2:
      target = universe2;
      output = &dmx3;
      break;

    case 3:
      target = universe3;
      output = &dmx4;
      break;

    default:
      return;
  }

  memcpy(target, data, length);

  for (uint16_t i = 0; i < length; i++) {
    output->write(i + 1, target[i]);
  }
}

void setup() {
  Serial.begin(115200);
  Serial.println("DMX Interface Starting");

  Ethernet.init(W5500_CS);

  Ethernet.begin(mac, ip);

  delay(1000);

  Serial.print("IP: ");
  Serial.println(Ethernet.localIP());

  dmx1.init(DMX1_TX);
  dmx2.init(DMX2_TX);
  dmx3.init(DMX3_TX);
  dmx4.init(DMX4_TX);

  if (artnetUdp.begin(ARTNET_PORT)) {
    Serial.println("Art-Net Ethernet Ready");
  } else {
    Serial.println("Art-Net UDP initialization failed");
  }
}

void loop() {
  int packetSize = artnetUdp.parsePacket();

  if (packetSize < ARTNET_HEADER_SIZE ||
      packetSize > sizeof(packetBuffer)) {
    if (packetSize > 0) {
      while (artnetUdp.available()) {
        artnetUdp.read();
      }
    }
    return;
  }

  int bytesRead = artnetUdp.read(
    packetBuffer,
    sizeof(packetBuffer)
  );

  if (bytesRead < ARTNET_HEADER_SIZE) return;

  if (memcmp(packetBuffer, "Art-Net\0", 8) != 0) return;

  uint16_t opcode =
    packetBuffer[8] |
    (packetBuffer[9] << 8);

  if (opcode != ARTNET_DMX) return;

  uint16_t universe =
    packetBuffer[14] |
    (packetBuffer[15] << 8);

  uint16_t length =
    (packetBuffer[16] << 8) |
    packetBuffer[17];

  if (length > 512) return;

  if (bytesRead < ARTNET_HEADER_SIZE + length) return;

  onDmxFrame(
    universe,
    length,
    &packetBuffer[ARTNET_HEADER_SIZE]
  );
}

```

---

# BOM

## Bill of Materials (BOM)
| Category | Item | Quantity | Unit Price (USD) | Total Price (USD) | Notes | URL |
|---|---|---:|---:|---:|---|---|
| Communication | W5500 | 1 | $4.51 | $4.51 | | [AliExpress](https://fr.aliexpress.com/item/1005009353017777.html) |
| Communication | MAX3485 Module RS-485 | 4 | $1.62 | $6.48 | | [AliExpress](https://fr.aliexpress.com/item/1005006007545162.html) |
| Controls | ESP-WROOM-32 | 1 | $6.83 | $6.83 | | [AliExpress](https://fr.aliexpress.com/item/1005012697513614.html) |
| Connectors | XLR 3-Pin Panel Mount Connectors Female | 4 | $1.22 | $4.88 | Pack of 4 connectors | [AliExpress](https://fr.aliexpress.com/item/1005008919369057.html) |
| Power | 5V 2A Power Supply | 1 | $3.47 | $3.47 | | [AliExpress](https://fr.aliexpress.com/item/1005005539475429.html) |
| Prototype | 12 Holes Bridge | 2 | $2.75 | $5.50 | | [AliExpress](https://fr.aliexpress.com/item/1005001742109041.html) |
| Fasteners | M3 Screws | 8 | — | — | At Home | |
| Fasteners | M3 Threaded Inserts | 8 | — | — | At Home | |
| Manufacturing | 3D-Printed Enclosure | 1 | — | — | At Home | |
| **TOTAL** | | | | **$31.67** | Excludes screws, inserts and 3D printing costs | |

---
