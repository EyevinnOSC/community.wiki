# Getting Started

This tutorial walks you through using Open Source Cloud for live transcoding and the different options available for streaming and distributing live content.

## Prerequisites

 - If you have not already done so, sign up for an [OSC account](https://app.osaas.io).
 - Be on a paid subscription plan
 - OSC command line tool [installed](https://docs.osaas.io/osaas-api-docs/docs/cli/usage.html). You need version v0.14.2 or higher.

For best guaranteed performance we recommend purchasing a reservation for at least 1 single premium node (200 EUR per month) but not required to getting started.

## Live Transcoding and CDN pull stream

In this scenario the CDN pulls the stream from the encoder instance in Open Source Cloud. We strongly recommend to place a CDN origin shield between the CDN distribution nodes and the encoder instance acting as origin.

![live_encoding_cdn_pull](https://github.com/Eyevinn/osaas/assets/7220788/ed706d5c-452a-4988-a309-275acca62d44)



