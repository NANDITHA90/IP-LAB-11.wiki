# Capture various Wi-Fi traffic as per the below instructions:

## **(a)** Open Wi-Fi (No Password) - Personal

![image](https://github.com/NANDITHA90/IP-LAB-11/assets/85455463/e74feb2a-aed5-44b0-98eb-98e63b9c73cd)


## **(b)** Wi-Fi with WPA2 – Personal (As an insider)

### **Probe Request**
![probe request](https://github.com/NANDITHA90/IP-LAB-11/assets/85455463/6f39ca6d-4cf2-461a-9030-0b0d7d5dece6)

### **Probe Response**
![probe response](https://github.com/NANDITHA90/IP-LAB-11/assets/85455463/935c0c53-af93-4963-9aed-616e30d2f458)

### **Authentication Request**
![authentication request](https://github.com/NANDITHA90/IP-LAB-11/assets/85455463/16cee975-d504-45f5-8b2d-4163771720ef)

### **Authentication Response**
![authentication response](https://github.com/NANDITHA90/IP-LAB-11/assets/85455463/0bbae597-cda2-49f7-b7f1-e41991a6ec4a)

### **Association Request**
![association request](https://github.com/NANDITHA90/IP-LAB-11/assets/85455463/f7de288c-bca1-48fc-8bde-3d8cc5486822)

**Association Response**
![association response](https://github.com/NANDITHA90/IP-LAB-11/assets/85455463/47c59817-7af7-47f6-b03b-410c3b556987)

**4-Way Handshake of WPA2**
- Capturing the 4-way handshake of wpa2 and analyzing the various keys transmitted during the process.
- **EAPOL Protocol**
![wpa2(4way hs)](https://github.com/NANDITHA90/IP-LAB-11/assets/85455463/50f1a569-146c-4500-9de9-c7b415ee22dd)



## **(c)** Wi-Fi with WPA2 – Personal (As an outsider)

- After capturing the traffic as an outsider, with the available information, try to identify the Wi-Fi header details.

**Beacon Frame**
![beacon frame(out)](https://github.com/NANDITHA90/IP-LAB-11/assets/85455463/93f722fe-d18b-4587-9bdb-0e1409f28229)

**Probe Request**
![probe req (outsider)](https://github.com/NANDITHA90/IP-LAB-11/assets/85455463/90ae2983-d4a8-4d66-9faf-58c85a1ac155)

**Probe Response**
![probe res(out)](https://github.com/NANDITHA90/IP-LAB-11/assets/85455463/9e9c6693-8bcc-46b2-9876-f049ca3d4e66)

**Acknowledgement**
![ack(out)](https://github.com/NANDITHA90/IP-LAB-11/assets/85455463/0baa6de5-263d-4b14-9c02-d6257ba9e9fd)




## **(d)** Wi-Fi with WPA3 – Personal

- Analyzing the difference between key exchanges in wpa2 and wpa3.

Comparing with the WPA2 PCAP file, we could observe that instead of Beacon Frame, Probe Request, and Probe Response, in WPA3 there are Clear-to-Send, Request-to-Send, Acknowledgement, and Data involved in the 802.11 packets.




## **(e)** Wi-Fi with WPA2 – Enterprise

- Analyzing the Wi-Fi header parameters for each of the traffic files captured.

**Beacon Frame**
![beacon frame(en)](https://github.com/NANDITHA90/IP-LAB-11/assets/85455463/bad14ac5-8bdd-44c5-a8e5-10346cb89d0e)

**Probe Response**
![probe req(en)](https://github.com/NANDITHA90/IP-LAB-11/assets/85455463/57e15b7f-058d-4943-b8a7-1744be7c97c0)

**Acknowledgement**
![ack(en)](https://github.com/NANDITHA90/IP-LAB-11/assets/85455463/6100aca8-bed4-4a68-8e23-008d8062a4a4)

**Authentication**
![authentication(en)](https://github.com/NANDITHA90/IP-LAB-11/assets/85455463/a7810985-1231-4186-87be-d216aab1a86f)

**Request Identity**
![request identity (en)](https://github.com/NANDITHA90/IP-LAB-11/assets/85455463/144dfbe4-99a7-469a-ac66-9d1cab512b08)

**Response Identity**
![response identity(rn)](https://github.com/NANDITHA90/IP-LAB-11/assets/85455463/763e71b6-8038-4700-941a-4cd60291fd20)

**4-Way Handshake of WPA3**
![4 way hs (en)](https://github.com/NANDITHA90/IP-LAB-11/assets/85455463/b6ea2d49-01c6-40b2-94a4-3ecd12094375)

The **main difference** between WPA2-Personal and WPA2-Enterprise is the **CREDENTIALS** that are used.


### WPA2 - PERSONAL
![wpa2(personal)](https://github.com/NANDITHA90/IP-LAB-11/assets/85455463/1e5f2849-427e-408d-a1ed-778bd412357c)

### WPA2 - ENTERPRISE
![wpa2(en)](https://github.com/NANDITHA90/IP-LAB-11/assets/85455463/193846da-8c8b-45a8-973b-992d338ba049)

# WARDRIVING (WIGILE - Mobile Application)

- Performing Wardriving using Wigile (Mobile Application) and recording the observation on various technical and sensitive details related to Wi-Fi which are available Public.

![wardriving](https://github.com/NANDITHA90/IP-LAB-11/assets/85455463/9afe6b7e-e285-4597-87ca-22cc765da637)

   -- We are able to see the **latitude and longitude location** of the **Access Point**.

   -- We are also able to see the **Channel** in which the Access Point is **broadcasting the beacons**.

   -- We are able to see the **AuthMode** and **MAC address** of the **Access Point**.

   -- The KML file was imported to **Google Earth** and the location of the different access points were seen in the map.
