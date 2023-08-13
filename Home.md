# Understanding Transport Layer Protocol

## 1. Open the pcap file “tcp” in Wireshark to answer the following questions.

### a. What is the IP address and TCP port number used by the client computer (source) that is transferring the file to gaia.cs.umass.edu?
![image](https://github.com/giridharan-6701/IP_Lab_Assignment_3/assets/94190302/e84c09ca-44f2-4e61-8d04-5e015f38b462)

From the Above Screenshot, Packet number 1 which sends SYN message to the Server is the client computer (source) trying to establish connection with the gaia.cs.umass.edu, The IP Address and Port Number of the Client Computer is the following:
> IP ADDRESS: 192.168.1.102

> PORT NUMBER: 1161

## b. What is the IP address of gaia.cs.umass.edu? On what port number is it sending and receiving TCP segments for this connection?
![image](https://github.com/giridharan-6701/IP_Lab_Assignment_3/assets/94190302/bd53e639-4ac5-4218-ac1e-bdf6890cd7e7)

From the Above Screenshot, Packet Number 2 Which Sends SYN/ACK Message to the Client Computer from the server responding to the client computer initial SYN Message, The IP Address and Port Number of the Server is the following:
> IP ADDRESS: 128.119.245.12

> PORT NUMBER: 80

## c. What is the sequence number of the TCP SYN segment that is used to initiate the TCP connection between the client computer and gaia.cs.umass.edu?
![image](https://github.com/giridharan-6701/IP_Lab_Assignment_3/assets/94190302/0e376168-71ac-4202-bd41-ae43a807c63b)

From the Above Screenshot, The Sequence number of the TCP SYN Segment is **0** that is used to initiate the TCP Connection between the client computer and gaia.cs.umass.edu
 
## What is it in the segment that identifies the segment as a SYN segment?
![image](https://github.com/giridharan-6701/IP_Lab_Assignment_3/assets/94190302/4a7e16d5-64d4-4624-b772-9cdbf8289e64)

From the Above Screenshot, While Expanding the FLAG (SYN), We can see the segment that identifies the segment as a SYN segment.

## d. What is the sequence number of the SYNACK segment sent by gaia.cs.umass.edu to the client computer in reply to the SYN? What is the value of the Acknowledgement field in the SYNACK segment? How did gaia.cs.umass.edu determine that value? What is it in the segment that identifies the segment as a SYNACK segment?
![image](https://github.com/giridharan-6701/IP_Lab_Assignment_3/assets/94190302/cab5eb98-6085-4d5d-b23e-4574012a3eda)


From the Above Screenshot, The sequence number of the SYNACK segment sent by gaia.cs.umass.edu to the client computer in reply to the SYN is **0**, the value of the Acknowledgement field in the SYNACK segment is **1**, the gaia.cs.umass.edu sets the value to 1 to the initial SYN packet.

## e. What is the sequence number of the TCP segment containing the HTTP POST command? Note that in order to find the POST command, you’ll need to dig into the packet content field at the bottom of the Wireshark window, looking for a segment with a “POST” within its DATA field.
![image](https://github.com/giridharan-6701/IP_Lab_Assignment_3/assets/94190302/1df73a4b-2a19-4d52-938f-12568e98f31d)

From the Above Screenshot, The sequence number of the TCP segment containing the HTTP POST command is **1**, To Filter the Packets to find POST Method we need to use filter query **tcp.flags.push==1** to Filter out the PSH Packets, Packet Number **4** Contains the POST method.

## f. Plot the RTT graph using Wireshark.
![image](https://github.com/giridharan-6701/IP_Lab_Assignment_3/assets/94190302/dbca558a-1732-429a-b320-1a01a250da2e)

To plow the RTT Graph Navigate Statistics> TCP STREAM GRAPHS > Round Trip Time.

## g. What is the length of each of the first six TCP segments (HTTP POST)?
![image](https://github.com/giridharan-6701/IP_Lab_Assignment_3/assets/94190302/335858d4-ef3c-4cee-b7f9-d38a5210bf80)
![image](https://github.com/giridharan-6701/IP_Lab_Assignment_3/assets/94190302/905d741c-974e-4f5d-9719-b03ee36b2446)

## h. Are there any retransmitted segments in the trace file? What did you check for (in the trace) in order to answer this question?
![image](https://github.com/giridharan-6701/IP_Lab_Assignment_3/assets/94190302/dd90767f-d553-434b-9539-1a72f7513ac5)

From the Above Screenshot, There is no retransmitted segment in the trace file, We can find out by applying **tcp.analysis.retransmission**.

![image](https://github.com/giridharan-6701/IP_Lab_Assignment_3/assets/94190302/22eb7c20-45ca-4230-b532-670a7f43ded9)
From the Above Screenshot, We can also say that there is no retransmission, as the Sequence number is increasing.

## i. What is the throughput (bytes transferred per unit time) for the TCP connection? Explain how you calculated this value.

Throughput is the Calculation of successful data transferred from source to destination within the time period. Higher Throughput means reliable fast data transfer, to calculate the Throughput in wireshark, Take the First ACK Packet (1 Byte No.4 Segment) and Last ACK Packet (164091 Bytes No.203 Segment), Find Difference Between Them Total Data = 164091 - 1 = **164090**. Total Transmission time can be calculated by the Difference of Time in First ACK Segment (0.026477 seconds in No.4 Segment) and the Time in Last ACK Segment (5.455830 seconds in No.203 Segment), Therefore Total time is 5.455830 - 0.026477 = **5.4294**. Therefore, Throughput of this TCP Connection = Total Data Transmitted / Total Time.

> Throughput = 164090 / 5.4294 = **30222** Bytes/Sec.

# 2. Open the pcap file “udp” in Wireshark to answer the following questions

## j. Select one UDP packet from your trace. From this packet, determine how many fields are in the UDP header. Name these fields.
![image](https://github.com/giridharan-6701/IP_Lab_Assignment_3/assets/94190302/d9a2b736-ef39-47ec-ad42-200a8971513a)

From the Above Screenshot, While Opening a UDP Packet (73), The number of fields in the UDP header is **5**, Following Fields are:
> Source Port

> Destination Port

> Length

> Checksum

> Payload

## k. By consulting the displayed information in Wireshark’s packet content field for this packet, determine the length (in bytes) of each of the UDP header fields.
![image](https://github.com/giridharan-6701/IP_Lab_Assignment_3/assets/94190302/cae2dc6e-2d25-4b28-825d-b91128751bee)

From the Above Screenshot, Any UDP Packet we are trying to open, The length of each of the UDP Header Fields is **8** Bytes.

## l. The value in the Length field is the length of what? Verify your claim with your captured UDP packet.
![image](https://github.com/giridharan-6701/IP_Lab_Assignment_3/assets/94190302/273f2fbd-100a-46ab-844c-5a03f1074122)

From the Above Screenshot, While Opening any UDP Packet, The Value in the length field is the length in octets including UDP Header and Data is **2** Bytes.

## m. What is the protocol number for UDP? Give your answer in both hexadecimal and decimal notation.
![image](https://github.com/giridharan-6701/IP_Lab_Assignment_3/assets/94190302/8a5d9c52-3c4f-48a7-93d7-190a899a385d)

From the Above Screenshot, While Opening any UDP Packet, Navigate to Internet Protocol Version 4> Protocol.
> Protocol Number: 17

> Hexadecimal: 11

## n. Examine a pair of UDP packets in which your host sends the first UDP packet and the second UDP packet is a reply to this first UDP packet. (Hint: for a second packet to be sent in response to a first packet, the sender of the first packet should be the destination of the second packet). Describe the relationship between the port numbers in the two packets.
![image](https://github.com/giridharan-6701/IP_Lab_Assignment_3/assets/94190302/f690bc69-03e7-49f4-a95b-9cf11c2e0bc3)

From the Above Screenshot, While Inspecting the First UDP Packet **get-request** Packet Number **72**, The Source Port is **4343** and the Destination port is **161**(Host A 192.168.1.102 -> Host B 192.168.1.104).

![image](https://github.com/giridharan-6701/IP_Lab_Assignment_3/assets/94190302/9f3f0ffc-7ee4-44dd-9ce8-49ff98492f1b)

From the Above Screenshot, While Inspecting the First UDP Packet **get-reply** Packet Number **73**, The Source Port is **161** and the Destination port is **4343**(Host B 192.168.1.104 -> Host A 192.168.1.102).

The Relationship between the port numbers in the two packets is **The source port in the get-request is same as the destination port in the get-response sent by Host A, Conversely, The Destination port in the get-request is same as the source port in the get-response sent by Host B.**