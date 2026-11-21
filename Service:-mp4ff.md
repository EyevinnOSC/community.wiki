# mp4ff

[mp4ff](https://app.osaas.io/dashboard/service/eyevinn-mp4ff) (serviceId `eyevinn-mp4ff`) is a collection of command-line tools for working with MP4/ISOBMFF files, with a focus on fragmented files used in MPEG-DASH, HLS fMP4 and CMAF streaming workflows. It is built from the [Eyevinn/mp4ff](https://github.com/Eyevinn/mp4ff) open source library. In Eyevinn Open Source Cloud (OSC) it is a **job**: you create an instance with the command line you need, and it exits when the job completes. License: MIT.

## What it can do
* Inspect MP4 files (`mp4ff-info`), list NAL units (`mp4ff-nallister`), parameter sets (`mp4ff-pslister`) and subtitles (`mp4ff-subslister`).
* Trim a fragmented MP4 to a time range (`mp4ff-crop`).
* Encrypt and decrypt fragmented MP4 with Common Encryption (`mp4ff-encrypt`, `mp4ff-decrypt`).
* Other tools in the repository's `cmd` directory, such as `mp4ff-mvhevc` and `mp4ff-defragment`.
* Read inputs from and write outputs to S3-compatible storage such as MinIO using `s3://` paths.

## Creating an instance
If your files are in S3-compatible storage (for example [MinIO on OSC](https://docs.osaas.io/osaas.wiki/Service%3A-MinIO.html), `minio-minio`), store the credentials as service secrets with `create-service-secret` (`serviceId: "eyevinn-mp4ff"`), for example `accesskeyid` and `secretaccesskey` (see [Working with Secrets](https://docs.osaas.io/osaas.wiki/User-Guide%3A-Working-with-Secrets.html)). Then call `create-service-instance` with `serviceId: "eyevinn-mp4ff"`:

```json
{
  "name": "inspectclip",
  "cmdLineArgs": "mp4ff-info -l s3://mybucket/clip.mp4",
  "awsAccessKeyId": "{{secrets.accesskeyid}}",
  "awsSecretAccessKey": "{{secrets.secretaccesskey}}",
  "s3EndpointUrl": "https://myminio.minio-minio.auto.prod-se.osaas.io"
}
```

The tool output appears in the job logs (`get-logs-for-instance`); check progress with `get-instance-status`. The same job with the OSC CLI:

```bash
osc create eyevinn-mp4ff inspectclip \
  -o cmdLineArgs="mp4ff-info -l s3://mybucket/clip.mp4" \
  -o awsAccessKeyId="{{secrets.accesskeyid}}" \
  -o awsSecretAccessKey="{{secrets.secretaccesskey}}" \
  -o s3EndpointUrl="https://myminio.minio-minio.auto.prod-se.osaas.io"
```

## Options

| Option | Required | Type | Meaning |
|---|---|---|---|
| name | Yes | string | Name of the job. Alphanumeric/word characters only (`^\w+$`), at most 20 characters. |
| cmdLineArgs | Yes | string | Full command line of the mp4ff tool to run: tool name, flags, and input/output paths. Example: `mp4ff-crop s3://input/VINN.mp4 s3://output/VINN-crop2.mp4` reads from the `input` bucket and writes the cropped file to the `output` bucket. Add `-h` to see a tool's usage, for example `mp4ff-info -h`. |
| awsAccessKeyId | No | string, sensitive | Access key ID of the S3-compatible storage holding the `s3://` paths used in `cmdLineArgs`. |
| awsSecretAccessKey | No | string, sensitive | Secret access key that pairs with awsAccessKeyId. |
| s3EndpointUrl | No | string | URL of the S3-compatible server (for example a MinIO instance on OSC) hosting the input and output buckets. |

Pass sensitive options as `{{secrets.NAME}}`; a reference must be the whole field value. The three S3 options can be omitted when the command does not use `s3://` paths.

## Using the instance
Tools usable in `cmdLineArgs`:

| Tool | What it does |
|---|---|
| `mp4ff-info` | Print a detailed report of a fragmented or progressive MP4 file |
| `mp4ff-encrypt` | Encrypt a fragmented MP4 using Common Encryption (CENC/CBCS) |
| `mp4ff-decrypt` | Decrypt a CENC/CBCS-encrypted fragmented MP4 |
| `mp4ff-crop` | Trim a fragmented MP4 to a time range |
| `mp4ff-nallister` | List NAL units (video elementary stream analysis) |

## Limitations
* A job runs once and exits; create a new instance (new name) for each run.

## Resources
* [mp4ff on GitHub](https://github.com/Eyevinn/mp4ff), with source code, full CLI reference and examples
* [Service: MinIO](https://docs.osaas.io/osaas.wiki/Service%3A-MinIO.html), S3-compatible object storage on OSC
* [Service: EasyVMAF](https://docs.osaas.io/osaas.wiki/Service%3A-EasyVMAF.html), companion service for VMAF video quality analysis
