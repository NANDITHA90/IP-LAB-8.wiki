# BITTORRENT LAB EXPERIMENT
### **1)** Download the BitTorrent software from the given link https://www.bittorrent.com/. 
### **2)** Then download any one Torrent file and then save it on your device. 
### **3)** Open Wireshark in the background by choosing the appropriate interface.
- ![image](https://github.com/NANDITHA90/IP-LAB-8/assets/85455463/1e121328-b3dd-4b2e-876b-7ae3168119ec)

### **4)** Then open your torrent file and start the download at least 20%.
- ![image](https://github.com/NANDITHA90/IP-LAB-8/assets/85455463/ce542dcb-92d9-4ecd-bf6f-bd7d82c98122)
- ![image](https://github.com/NANDITHA90/IP-LAB-8/assets/85455463/9968c24b-5300-473a-97ff-e598666ac543)

### **5)** Stop the capture and document the answers to the following questions:
- ![image](https://github.com/NANDITHA90/IP-LAB-8/assets/85455463/56239a6a-0099-4edf-9a8f-3c54309ff778)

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
  - It moves them from **seeders to leechers** via a **torrent client** (a separate program that reads all the information in the .torrent file and connects users to exchange data).
  - Anyone who wants the file uses a program called a **BitTorrent client** to **request it from a seed**.
  - The client is sent one of the pieces and gets all the remaining pieces, over a while, from other people's computers through P2P communication.
  - At any moment, each computer is downloading some parts of the file from some of these peers and uploading other parts of the file to other peers.
  - All the computers cooperating in this way at any time are called a **swarm**.
  - The more popular a file is, the more computers there are in the swarm and the quicker the process is all around.
  - The torrent client connects to a tracker, which holds the IP addresses of the devices in a swarm. The tracker forwards the IP addresses to all torrent clients to ensure all peers are connected.
  - The torrent client starts the download. Once it receives sufficient bits of data, it also begins to upload the file for the benefit of other users.
  - 


- **(c)** Protocol Level Analysis.
- **(d)** Tracker’s status.
  - ![image](https://github.com/NANDITHA90/IP-LAB-8/assets/85455463/560c48ee-7040-454a-a489-8e0756b3b97f)

- **(e)** DHT status
  - 
- **(f)** Identify other peers involved in the communication.
- **(g)** Try to identify the name of the file downloaded.


