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

## d. What is the sequence number of the SYNACK segment sent by gaia.cs.umass.edu to the client computer in reply to the SYN? 

What is the value of the Acknowledgement field in the SYNACK segment? How did gaia.cs.umass.edu determine that value? What is it in the segment that identifies the segment as a SYNACK segment?
