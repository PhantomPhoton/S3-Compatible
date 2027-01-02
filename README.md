[![GitHub release](https://img.shields.io/github/release/PhantomPhoton/S3-Compatible.svg)](https://GitHub.com/PhantomPhoton/S3-Compatible/releases/)
[![HA integration usage](https://img.shields.io/badge/dynamic/json?color=41BDF5&logo=home-assistant&label=integration%20usage&suffix=%20installs&cacheSeconds=15600&url=https://analytics.home-assistant.io/custom_integrations.json&query=$.s3_compatible.total)](https://analytics.home-assistant.io/custom_integrations.json)

# S3 Compatible for Home Assistant

A Home Assistant custom integration to support uploading backups to S3 compatible endpoints. This is a slight modification of the official [AWS S3](https://www.home-assistant.io/integrations/aws_s3) integration.

## Known Working Services

* [Amazon S3](https://aws.amazon.com/s3)
* [MinIO](https://min.io)
* [MEGA S4](https://mega.io/objectstorage)
* [Scaleway Object Storage](https://www.scaleway.com/en/object-storage)
* [Storj](https://www.storj.io/cloud-object-storage)
* [Cloudflare R2](https://www.cloudflare.com/developer-platform/products/r2)
* [Backblaze](https://www.backblaze.com/cloud-storage)
* [IDrive® e2](https://www.idrive.com/s3-storage-e2)
* [Hetzner Object Storage](https://www.hetzner.com/storage/object-storage)
* [SeaweedFS](https://seaweedfs.com)
* [e24cloud](https://www.e24cloud.com/en/api-e24files)
* [OVH](https://www.ovhcloud.com)
* [Garage](https://garagehq.deuxfleurs.fr) - Region defaults to "garage"

## Installation

You can install this component in two ways: via the Home Assistant Marketplace or manually.

### Option A: Installing via the Home Assistant Marketplace

1. In Home Assistant, go to **Settings -> Marketplace**
2. Search for `S3 Compatible`
3. Select `S3 Compatible` and install it
4. Restart Home Assistant
5. [Set up a new backup target location](https://my.home-assistant.io/redirect/config_flow_start/?domain=s3_compatible)
6. Once finished, it will show up as an available backup target

### Option B: Manual installation (custom_component)

1. Copy the `custom_components/s3_compatible` directory to your custom_components directory
2. Restart Home Assistant
3. Go to "Settings->Devices & Services".
4. Click "+ Add Integration".
5. Search for "S3 Compatible"
6. Select the integration and **Follow setup workflow**
7. Once finished, it will show up as an available backup target

## Upload performance

Large backups are uploaded in parts (S3 multipart upload). Two optional settings, in the collapsed **Upload performance** section of the setup and **Reconfigure** forms, control how fast this goes and how much memory it uses:

* **Part size** (5–256 MiB, default 20): the size of each uploaded part.
* **Parts uploaded at once** (1–8, default 1): how many parts are sent in parallel.

Each part is held in memory while it uploads, so peak memory use is roughly **(parts uploaded at once + 1) × part size**. The defaults keep the original behaviour (about 40 MB) and are safe on any hardware.

Larger parts use more memory but reduce requests; for very large backups, check
your S3 provider's part-count limit.

Transient upload failures (HTTP 429, 500, 502, 503, 504, connection errors, and
timeouts) are retried up to three times. Multipart initiation is not retried.

| Hardware / connection | Suggested settings | Approx. peak memory |
| --- | --- | --- |
| Raspberry Pi or 1–2 GB RAM, or a slow upload connection | 20 MiB × 1 (default) | ~40 MB |
| 4 GB+ RAM (e.g. HA Green, Yellow, mini PC) with a good upload | 32 MiB × 3 | ~130 MB |
| 8 GB+ RAM with a fast upload (hundreds of Mbit/s or more) | 64 MiB × 4 | ~320 MB |

Notes:

* More parts in parallel helps most on fast connections, where a single connection cannot fill the line. On a slow connection it will not make the upload finish sooner, and it uses more of your bandwidth while the backup uploads.
* For **Storj**, 64 MiB parts match Storj's segment size and are the most efficient choice.
* If your backup is encrypted, Home Assistant encrypts it while uploading, so CPU speed can become the limit before your connection does.

## Version updates

Creating a Git tag runs the **Version bump** workflow, which increments the patch version in `custom_components/s3_compatible/manifest.json` and opens or updates a pull request. To bump a major or minor version instead, run **Actions → Version bump → Run workflow** and enter the desired higher `X.Y.Z` version. The version change is proposed as a pull request; it is not applied directly to the default branch.

# My other Home Assistant custom components

* [Setup Codes](https://github.com/PhantomPhoton/Setup-Codes) - Integrated database of Matter and HomeKit device Setup Codes
* [Matter Extensions](https://github.com/PhantomPhoton/Matter-Extensions) - Provide additional Matter functionality for devices that Home Assistant does not provide yet
  
