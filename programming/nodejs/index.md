---
layout: default-layout
title: Index - Dynamsoft Capture Vision Node.js Edition
description: Overview of Dynamsoft Capture Vision Node.js Edition, covering system requirements, installation, a barcode reading example, and links to the samples.
keywords: index, node.js, nodejs, npm
needAutoGenerateSidebar: true
---

# Introduction to Dynamsoft Capture Vision Node.js Edition

Dynamsoft Capture Vision (DCV) Node.js Edition enables you to develop applications for barcode reading, label recognition, document border detection, and result parsing with Node.js. It is a Node.js wrapper for the [C++ Edition]({{ site.dcvb_cpp }}), and its npm package is <a href="https://www.npmjs.com/package/dynamsoft-capture-vision-for-node" target="_blank">dynamsoft-capture-vision-for-node</a>.

## System Requirements

### Supported Platforms

**Windows**
- Architectures: x64, x86

**Linux**
- **x64**
	- Dependencies: glibc 2.17 or higher
- **ARM64**
	- Dependencies: glibc 2.32 or higher

**macOS**
- Supported Versions: macOS 12 (Monterey) and higher
- Architectures: x64, Apple Silicon

### Runtime Environment

- Node.js 16 and above

## Installation

Run the following commands in your project directory:

```sh
npm i dynamsoft-capture-vision-for-node@3.6.6000 -E
npm i dynamsoft-capture-vision-for-node-model@3.6.6000 -E
```

The second package contains the AI models. Text recognition needs it, and so does barcode reading with any template other than `PT_READ_BARCODES_SPEED_FIRST`. Install the same version of both packages.

npm installs the native libraries for the operating system and architecture of the current machine. To deploy to a different platform, also install the library package of that platform. For example, run the following command for Linux ARM64:

```sh
npm i dynamsoft-capture-vision-for-node-lib-linux-arm64@3.6.6000 -f -E
```

## Getting Started with DCV Node.js Edition

The following example reads the barcodes in an image file. To try it, download <a href="https://github.com/Dynamsoft/capture-vision-nodejs-samples/blob/main/AllSupportedBarcodeTypes.png" target="_blank">AllSupportedBarcodeTypes.png</a> to your project directory.

```js
const { LicenseManager, CaptureVisionRouter, EnumPresetTemplate } = require('dynamsoft-capture-vision-for-node');

LicenseManager.initLicense('DLS2eyJvcmdhbml6YXRpb25JRCI6IjIwMDAwMSJ9');

(async()=>{
  // The second parameter `templateName` tells the SDK how to process this image.
  let result = await CaptureVisionRouter.captureAsync('./AllSupportedBarcodeTypes.png', EnumPresetTemplate.PT_READ_BARCODES_READ_RATE_FIRST);
  for(let item of result.barcodeResultItems){
    console.log(item.text);
  }

  // Terminate workers so you can exit the process.
  // Don't call it if you still need to use the SDK.
  await CaptureVisionRouter.terminateIdleWorkers();
})();
```

> The string "DLS2eyJvcmdhbml6YXRpb25JRCI6IjIwMDAwMSJ9" here is a free public trial license. Note that network connection is required for this license to work. When it expires, you can [request a trial license](#license-subscription).

`captureAsync` processes the image in a worker thread. The synchronous method `capture` processes it on the main thread.

The Node.js Edition does not have an API reference. The type declarations in the npm package list the classes and methods, and the [C++ user guides]({{ site.dcvb_cpp }}user-guide/index.html) explain the other tasks. For templates, multi-page files, and raw image data, see the <a href="https://github.com/Dynamsoft/capture-vision-nodejs-samples#readme" target="_blank">README of the package</a>.

## Samples

The samples are in the <a href="https://github.com/Dynamsoft/capture-vision-nodejs-samples" target="_blank">capture-vision-nodejs-samples</a> repository.

| Sample Name | Description |
| --- | --- |
| <a href="https://github.com/Dynamsoft/capture-vision-nodejs-samples/tree/main/express" target="_blank">express</a> | Deploy a barcode decoding service in Express. |
| <a href="https://github.com/Dynamsoft/capture-vision-nodejs-samples/tree/main/koa" target="_blank">koa</a> | Deploy a barcode decoding service in Koa. |
| <a href="https://github.com/Dynamsoft/capture-vision-nodejs-samples/tree/main/lambda" target="_blank">lambda</a> | Deploy a barcode decoding service in AWS Lambda. |
| <a href="https://github.com/Dynamsoft/capture-vision-nodejs-samples/tree/main/pdf-advanced" target="_blank">pdf-advanced</a> | Control the DPI of PDF pages before you read barcodes from them. |

## License Subscription

To develop and run your application with Dynamsoft Capture Vision SDK, you need an active license key:

* <a href = "https://www.dynamsoft.com/customer/license/trialLicense?utm_source=docs&product=dbr&package=desktop" target = "_blank">Request a trial license for barcode reading</a>
* <a href = "https://www.dynamsoft.com/customer/license/trialLicense?utm_source=docs&product=dcv&package=desktop" target = "_blank">Request a trial license for label recognition, document capture, and the other features</a>

## Contact Us

<a href = "https://www.dynamsoft.com/company/customer-service/#contact" target = "_blank">Feel free to contact us if you have any questions.</a>
