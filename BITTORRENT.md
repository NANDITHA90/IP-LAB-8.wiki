# BITTORRENT LAB EXPERIMENT
### **1)** Download the BitTorrent software from the given link https://www.bittorrent.com/. 
  - ![image](https://github.com/NANDITHA90/IP-LAB-8/assets/85455463/8d1f4011-2b20-4f46-b71d-b42344b5a6d3)

### **2)** Then download any one Torrent file and then save it on your device. 
  - ![Screenshot (443)](https://github.com/NANDITHA90/IP-LAB-8/assets/85455463/2b66dfb7-2a63-4263-b922-f854aecc4a40)

### **3)** Open Wireshark in the background by choosing the appropriate interface.
  - ![image](https://github.com/NANDITHA90/IP-LAB-8/assets/85455463/a175828b-d243-4008-9de2-de6465c7036e)

### **4)** Then open your torrent file and start the download at least 20%.
  - ![Screenshot (444)](https://github.com/NANDITHA90/IP-LAB-8/assets/85455463/931e303f-9816-490d-be4a-af68c84784ac)
  - ![Screenshot (446)](https://github.com/NANDITHA90/IP-LAB-8/assets/85455463/1e61ece1-82d7-468f-9677-0ca1532e9550)

- Stop the capture and document the answers to the following questions:
- ![image](https://github.com/NANDITHA90/IP-LAB-8/assets/85455463/e6e369a0-aaf1-44cf-ba64-a5c151761b99)
 
- **(a)** Give a detailed study about the working of BitTorrent in your downloading scenario. 
  - Seeder: A user who has a complete copy of the file and is actively sharing it.
  - Leecher: A user who is in the process of downloading the file.
  - Torrent File: A small file with metadata about the file you want to download.
  - Tracker: A server that helps peers (downloaders and seeders) find each other.
  - Piece and Block: In the BitTorrent application, data is split into smaller pieces which sent between peers, and then each piece can split into Blocks, which is transmission unit in the network, but BitTorrent protocol only accept transferred pieces.

- **(b)** Working of BitTorrent.
  - BitTorrent is a communication protocol for peer-to-peer file sharing (P2P), enabling users to distribute data and electronic files over the Internet in a decentralized manner.
  - **Torrent** doesn't depend on a centralized server for storing files.
  - Bits of data from **individual large files** are saved in participating computers (**PEERS**) in a network (**SWARM**) to facilitate the file-sharing process.
  - P2P communication protocol like BitTorrent **breaks down the files into pieces**.
  - The downloading peer requests specific pieces of the file from the connected peers.
  - It moves them from **seeders to leechers** via a **torrent client** (a separate program that reads all the information in the .torrent file and connects users to exchange data).
  - Anyone who wants the file uses a program called a **BitTorrent client** to **request it from a seed**.
  - The client is sent one of the pieces and gets all the remaining pieces, over a while, from other people's computers through P2P communication.
  - At any moment, each computer is downloading some parts of the file from some of these peers and uploading other parts of the file to other peers.
  - All the computers cooperating in this way at any time are called a **swarm**.
  - The more popular a file is, the more computers there are in the swarm and the quicker the process is all around.
  - The torrent client connects to a tracker, which holds the IP addresses of the devices in a swarm. The tracker forwards the IP addresses to all torrent clients to ensure all peers are connected.
  - The torrent client starts the download. Once it receives sufficient bits of data, it also begins to upload the file for the benefit of other users i.e., Peers respond by sending the requested pieces to the downloading peer. While downloading, the peer also starts uploading the pieces it has to other peers.

- **(c)** Protocol Level Analysis.
  - **Handshake**: Initiating communication, peers exchange handshake messages containing protocol identifiers, info_hash, and peer_id. 
  - **Keep-Alive**: Empty message sent to maintain the connection.
  - **Interested/Not Interested**: Indicate whether a peer is interested in the pieces another peer has.
  - **Have**: Sent when a peer has downloaded a specific piece.
  - **Bitfield**: Indicates which pieces a peer has.
  - **Request**: Sent to request a specific piece from another peer.
  - **Piece**: Contains a piece of the file requested by another peer.
  - **Cancel**: Sent to cancel a request previously made.
  - **Port**: Sent by a peer to inform about its listening port for incoming connections.

- **(d)** Tracker’s status.
  - ![image](https://github.com/NANDITHA90/IP-LAB-8/assets/85455463/560c48ee-7040-454a-a489-8e0756b3b97f)
  - ![Screenshot (444)](https://github.com/NANDITHA90/IP-LAB-8/assets/85455463/71fa67ee-8e59-4320-951c-7f64b8575d63)


- **(e)** DHT status
  - ![image](https://github.com/NANDITHA90/IP-LAB-8/assets/85455463/7d54d1ed-c579-4985-9e58-106db3a2198c)
  - ![image](https://github.com/NANDITHA90/IP-LAB-8/assets/85455463/227bffbd-bc5e-4b52-9294-56e9ef6f5d05)
  - ![Screenshot (445)](https://github.com/NANDITHA90/IP-LAB-8/assets/85455463/167d7611-a10e-4a9a-aa82-4b10fa722a2f)


- **(f)** Identify other peers involved in the communication.
  - ![image](https://github.com/NANDITHA90/IP-LAB-8/assets/85455463/4e5029bc-9b0f-4ef9-9739-b79841b7c12d)
  - ![image](https://github.com/NANDITHA90/IP-LAB-8/assets/85455463/54564f42-96bf-41df-9838-d7fb916b9b24)

- **(g)** Try to identify the name of the file downloaded.
  - File Name : **BIG BUCK BUNNY**
  - ![image](https://github.com/NANDITHA90/IP-LAB-8/assets/85455463/ba7fe8ae-3d26-4291-b83f-b2db2d242126)


### **5)** Export the 20% of data you have captured as traffic in Wireshark while downloading files in Torrent.
  - Select the required packets and click on **FILES > EXPORT SPECIFIED PACKETS > GIVE THE REQUIRED DETAILS > EXPORT**
  - ![image](https://github.com/NANDITHA90/IP-LAB-8/assets/85455463/90d08837-5e85-4a2f-988d-e29a534e99cf)

### **6)** After the Download completes and when it starts seeding, open the Wireshark and analyze the information being transferred in that traffic. Document the difference in Network traffic. 
  - During Seeding :
  - ![Screenshot (438)](https://github.com/NANDITHA90/IP-LAB-8/assets/85455463/3e1376eb-9188-4c45-bdb8-9d5f3ace7f17)
  - Wireshark : 
  - ![image](https://github.com/NANDITHA90/IP-LAB-8/assets/85455463/fd7f747a-fdbf-43fa-8dc7-b9eb856ea820)
  
**(a)** Download Phase:
![Screenshot (437)](https://github.com/NANDITHA90/IP-LAB-8/assets/85455463/83c47288-d328-4b85-91d0-97e5ee32d1af)
  - During the download phase, BitTorrent client primarily acts as a leecher, actively downloading pieces of the file from other seeders and peers in the torrent swarm.
  - Network traffic in the download phase primarily consists of client sending requests for specific pieces it needs and receiving those pieces from other peers.
  - The Client is primarily consuming data (downloading) from other peers in this phase.
  - Download phase traffic is characterized by a higher download rate compared to upload rate.

- **In Wireshark :**
![Screenshot (447)](https://github.com/NANDITHA90/IP-LAB-8/assets/85455463/afb65f00-6fdf-4bd5-ac21-2e20b7f31f87)
![Screenshot (452)](https://github.com/NANDITHA90/IP-LAB-8/assets/85455463/74d9df6e-400f-4a49-83f5-0c02493f2e9d)

  - We can observe a **significant amount of incoming traffic**, representing data being received by the client.
  - Mixed packet data like Requests for data (piece requests), responses (piece transfers), and handshake packets for establishing connections with other peers.
  - Captures packets related to establishing connections, request packets, and response packets that contain the pieces of the file being downloaded.
  - Here, the client requests specific pieces of the file and receives those pieces from different peers.

**(b)** Seeding Phase:
![Screenshot (438)](https://github.com/NANDITHA90/IP-LAB-8/assets/85455463/4f3e6641-f759-42cd-9ab6-c0c325f6b7dc)

  - During the seeding phase, BitTorrent client primarily acts as a seeder, actively sharing the complete file with other peers in the swarm.
  - Network traffic in the seeding phase primarily consists of the client uploading pieces of the file to other peers.
  - The Client is primarily producing data (uploading) to share with other peers in this phase.
  - Seeding phase traffic is characterized by a higher upload rate compared to download rate.

- **In Wireshark :**
![Screenshot (452)](https://github.com/NANDITHA90/IP-LAB-8/assets/85455463/3c317e3d-c21c-4d5f-b156-5686fe4bb0b0)

  - We can observe a significant amount of outgoing traffic, representing data being sent by the client.
  - The types of packets captured by Wireshark change. 
  - The client will send out piece transfer packets to other peers, as well as keep-alive and status update packets to maintain connections.
  - We can also observe handshake packets at the beginning of connections with new peers.
  - The traffic patterns during seeding focus on the client sending pieces of the downloaded file to other peers. 
  - We can also observe that the upload rates and piece transfers, as well as acknowledgment packets from receiving peers confirming successful receipt of pieces.