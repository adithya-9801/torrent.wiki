
1. Download the BitTorrent software from the given link https://www.bittorrent.com/.

Then open your torrent file and start the download at least 20%. Stop the capture and document the answers tothe following questions:

Give a detailed study about the working of BitTorrent in your downloading scenario. 

__Working of BitTorrent:__

    1.A computer joins a BitTorrent network by loading a torrent file into the BitTorrent client.__
    2.BitTorrent network contacts a tracker specified in the torrent file. This tracker contains a special server keeping a track of all connected computers
    3.The BitTorrent client then downloads the bits of files in the torrent.
    4.The BitTorrent clients then upload that data to other BitTorrents.
    5.This creates a huge swarm of BitTorrents downloading and uploading the same torrent.


_Protocol Level Analysis:_

_BitTorrent peer-to-peer (P2P) protocol finds users with files other users want and then downloads pieces of the files from those users simultaneously. Consequently, transmission rates are faster than with http and ftp, which both download files sequentially from only one source._

d.Tracker’s status.

![image](https://github.com/adithya-9801/torrent/assets/103358857/5f87f7ea-d839-42e9-a735-75d1132d4203)

_The "tracker" of a P2P system is used to lookup which peers hold (or partially hold) a given object. There are various designs for the tracker function, from a single-server tracker, to multiple-server tracker system, to DHT-based serverless systems._


e.DHT status:

![image](https://github.com/adithya-9801/torrent/assets/103358857/831e0f75-dd8b-4358-ab2a-412e3765f52f)

_The Distributed Hash Table (DHT) network is a feature in uTorrent that allows us to download torrents from other users who have not shared their torrent file. By enabling DHT, we can improve the stability of the torrent downloads and increase the number of sources for our file._


f. Identify other peers involved in the communication 

![image](https://github.com/adithya-9801/torrent/assets/103358857/b2e824d2-c61c-415e-a8cd-99b29955f21d)


g. Try to identify the name of the file downloaded.

![image](https://github.com/adithya-9801/torrent/assets/103358857/189a311e-8a85-4dfc-8240-a5eb1ee1a1c7)


_In the filter, we can filter out 200-OK responses and see the data of the website._

_We can also see metadata of the file being transferred in the form of hash in the UDP filter_


![image](https://github.com/adithya-9801/torrent/assets/103358857/3217a573-ed62-4760-b7b2-9059e438bc44)




2. Try to export the 20% of data you have captured as traffic in Wireshark while downloading files in Torrent.


![image](https://github.com/adithya-9801/torrent/assets/103358857/8e6d751d-87e9-42e4-a413-0a4f2313f6a3)



(i) After the Download completes and when it starts seeding, open the Wireshark and analyze the information being transferred in that traffic. Document the difference in Network traffic. 

![image](https://github.com/adithya-9801/torrent/assets/103358857/e56aee16-dd43-4f5b-ae8c-b7012f58b61e)






![image](https://github.com/adithya-9801/torrent/assets/103358857/e0a663d4-b8fc-45de-ad58-643714b56fe5)


_Seeders mainly upload pieces of the file to other peers, and the uploading traffic is usually more consistent_

 