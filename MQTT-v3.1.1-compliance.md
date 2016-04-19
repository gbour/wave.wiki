legend:
* DONE: compliance point is implemented and tested
* CLIENT: point must be implemented on client side
* NOT COMPLIANT: point is implemented, but not strictly following the norm (usually is less strict) 

**[DONE]**
> **[MQTT-1.5.3-1]**
> The character data in a UTF-8 encoded string MUST be well-formed UTF-8 as defined by the Unicode specification [Unicode] and restated in RFC 3629 [RFC3629]. In particular this data MUST NOT include encodings of code points between U+D800 and U+DFFF. If a Server or Client receives a Control Packet containing ill-formed UTF-8 it MUST close the Network Connection.

Utf8 is transparently supported. wave_utf8:validate() checks binary string is valid utf8 string (excluding controle characters and special utf8 ranges)

**[DONE]**
> **[MQTT-1.5.3-2]**
> A UTF-8 encoded string MUST NOT include an encoding of the null character U+0000. If a receiver (Server or Client) receives a Control Packet containing U+0000 it MUST close the Network Connection.

See 1.5.3-1

**[DONE]**
> **[MQTT-1.5.3-3]**
> A UTF-8 encoded sequence 0xEF 0xBB 0xBF is always to be interpreted to mean U+FEFF ("ZERO WIDTH NO-BREAK SPACE") wherever it appears in a string and MUST NOT be skipped over or stripped off by a packet receiver.

Nothing done

**[DONE]**
> **[MQTT-2.2.2-1]**
> Where a flag bit is marked as “Reserved” in Table 2.2 - Flag Bits, it is reserved for future use and MUST be set to the value listed in that table.

Flags are checked in mqtt_msg:checkflags(MQTTVerb, Flags).

**[DONE]**
> **[MQTT-2.2.2-2]**
> If invalid flags are received, the receiver MUST close the Network Connection.

checkflags() throws exception is not valid, and client connection is closed

**[DONE]**
> **[MQTT-3.1.0-1]**
>  After a Network Connection is established by a Client to a Server, the first Packet sent from the Client to the Server MUST be a CONNECT Packet.

Client is immediately disconnected if 1st packet is not a CONNECT

**[DONE]**
> **[MQTT-3.1.0-2]**
> The Server MUST process a second CONNECT Packet sent from a Client as a protocol violation and disconnect the Client.

Client is immediately disconnected if the broker receives a 2d CONNECT packet when connected

**[DONE]**
> **[MQTT-3.1.2-1]**
> If the protocol name is incorrect the Server MAY disconnect the Client, or it MAY continue processing the CONNECT packet in accordance with some other specification. In the latter case, the Server MUST NOT continue to process the CONNECT packet in line with this specification.

Authorized protocol names are **MQIsdp** (for MQTT v3.1) and **MQTT** (for MQTT v3.1.1). 
In case of invalid protocol name received in CONNECT packet, the client is immediate disconnected.

**[DONE]**
> **[MQTT-3.1.2-2]**
> The Server MUST respond to the CONNECT Packet with a CONNACK return code 0x01 (unacceptable protocol level) and then disconnect the Client if the Protocol Level is not supported by the Server.

Authorized protocol version are **3** for MQTT 3.1 (along with *MQIsdp* name) and **4** for MQTT 3.1.1 (along with *MQTT* name).
In case of invalid protocol version, the broker returns and CONNACK packet with 0x01 code, and close the client connection.

**[DONE]**
> **[MQTT-3.1.2-3]**
> The Server MUST validate that the reserved flag in the CONNECT Control Packet is set to zero and disconnect the Client if it is not zero.

If CONNECT reserved flag is not set to 0, client is immediately disconnected

**[DONE]**
> **[MQTT-3.1.2-22]**
> If the User Name Flag is set to 0, the Password Flag MUST be set to 0.

If Password flag is set while Username one's is not, client is disconnected

**[CLIENT]**
>  [MQTT-3.1.2-23]
>  It is the responsibility of the Client to ensure that the interval between Control Packets being sent does not exceed the Keep Alive value. In the absence of sending any other Control Packets, the Client MUST send a PINGREQ Packet.


**[DONE]**
> **[MQTT-3.1.2-24]**
> If the Keep Alive value is non-zero and the Server does not receive a Control Packet from the Client within one and a half times the Keep Alive time period, it MUST disconnect the Network Connection to the Client as if the network had failed.

Client is disconnected after **(1.5 * KeepAlive)** seconds of inactivity (no valid MQTT packet received).
If no keepalive is set at connection (0 value), a default **300** seconds keepalive is set (_currently hardcoded_)

**[NOT COMPLIANT]**
> **[MQTT-3.1.3-5]**
> The Server MUST allow ClientIds which are between 1 and 23 UTF-8 encoded bytes in length, and that contain only the characters "0123456789abcdefghijklmnopqrstuvwxyzABCDEFGHIJKLMNOPQRSTUVWXYZ".

client-id is not bounded (min length of 0, and max length relative to max string/packet size).
client-id can contains any utf-8 character.

**[DONE]**
> **[MQTT-3.1.3-6]**
> A Server MAY allow a Client to supply a ClientId that has a length of zero bytes. However if it does so the Server MUST treat this as a special case and assign a unique ClientId to that Client. It MUST then process the CONNECT packet as if the Client had provided that unique ClientId.

if client connects with 0-bytes ClientId, the broker autogenerates a unique ClientId: "auto-" + uuid()


