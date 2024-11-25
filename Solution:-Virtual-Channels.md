# Getting Started

## About Virtual Channels

Virtual channels is a technology where you can generate linear TV channels from a library of Video On-Demand (VOD) files without having to do any live transcoding. This is the most cost-efficient solution to generate linear TV channels at scale.

<img width="960" alt="Bild1" src="https://github.com/user-attachments/assets/cdbcba83-7787-4bdc-b442-47cdbe5a0bdb">

A live transcoder converts a video signal into downloadable media chunks and a playlist that is continuously updated with links to new media chunks. A video player continuously polls this playlist and downloads added media chunks and stitch these together in the player. The media chunks are created in real-time.

Video on-demand (VOD) also consists of a playlist of downloadable media chunks with the difference that these are created once and not in real time.

A virtual channels engine also produces a playlist that it continuously updates with new media chunks but the difference is that does not produce any new media chunks and reuses the media chunks from the VOD. The video player interprets this as a live playlist and handles it as a live stream. This is an efficient approach for providing a linear TV channels that mainly consists of pre-produced and non-live content, and as no real-time transcoding needs to take place you can scale this out and provide a great number of channels with a very low CPU consumption.
