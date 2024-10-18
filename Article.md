# Optimizing Image Performance with Azure Blob Storage, Compression, and WebP Conversion

When I first encountered slow loading times on our website, especially with large [PNG](https://en.wikipedia.org/wiki/PNG) and [JPEG](https://en.wikipedia.org/wiki/JPEG), I realized that optimizing image performance was crucial for improving user experience, particularly for those on slower networks. However, since I have no control over content generation (as it’s done by another entity), my role was to consume and serve their content efficiently. Using Azure Blob Triggers, I set up an automated process to listen for image uploads, apply dynamic compression, and convert images to the efficient WebP format.

## Step 1: Caching

Since the content along with its images rarely changes, I implemented caching to reduce load times for repeated views. The cache stores images locally, cutting down the time it takes to reload the same resources, [Example here](https://amstyles.github.io/web-image-optimisation-sample/) & [Performance figures](https://amstyles.github.io/web-image-optimisation-sample/uncompressed_results.html). Below is an example of how I added cache headers when the image isn’t cached yet:

```javascript
if (!properties.cacheControl) {
  await originalBlobClient.setHTTPHeaders({
    blobCacheControl: cacheControlValue, // cacheControlValue="public,max-age:604800" [1 week]
    blobContentType: properties.contentType,
  });
}
```

Even though caching improved subsequent loads, the initial load was still slow. I realized I needed to explore additional optimization strategies to enhance that first load as well.

## Step 2: Lossy Compression

I started experimenting with [Lossy Compression](https://en.wikipedia.org/wiki/Lossy_compression), which reduces file sizes by selectively discarding some data thereby reducing the image quality. I applied lossy compression to reduce file sizes, keeping the balance between quality and performance. For smaller elements like cards, I generated a lower-resolution version while keeping high-resolution images for larger displays in their original formats (JPEG/PNG), I used an [online tool](https://cloudconvert.com/jpeg-to-webp) for this as I was just experimenting.

## Step 3: WebP Format with Compression, retaining 80% Quality.

Next, I started looking into **[WebP](https://en.wikipedia.org/wiki/WebP)**, a modern image format that offers excellent compression without compromising quality. I applied 80% quality lossy compression to all images, reducing file sizes by up to 95% and then uploaded the WebP versions back to Azure Blob Storage. You can [compare quality here](https://amstyles.github.io/web-image-optimisation-sample/compare.html). For the compression and conversion, I used the [Sharp](https://www.npmjs.com/package/sharp) Node.js library, a high-performance library for image processing. It allows you to resize, convert, and manipulate images in various formats quickly and efficiently. It is suitable for handling large images and bulk processing with minimal memory usage.

```javascript
const sharp = require("sharp");

const webpBuffer = await sharp(originalImageBuffer)
  .webp({ quality: 80 })
  .toBuffer();

await webpBlobClient.upload(webpBuffer, webpBuffer.length, {
  blobHTTPHeaders: { blobContentType: "image/webp" },
});
```

## Step 4: Dynamic Compression

Uniform compression caused quality loss in low-resolution images, so I built a dynamic compression algorithm. This algorithm compresses images based on their resolution, allowing aggressive compression for larger images and lighter compression for smaller ones:

```javascript
const convertImageBufferToWebp = async (originalImageBuffer) => {
  const image = sharp(originalImageBuffer);
  const { width, height, size: originalSize } = await image.metadata();

  let quality;
  if (originalSize <= targetSizeBytes) {//100KB for this use-case
    quality = 100;
  } else if (width * height > 2000 * 2000) {
    quality = 40;
  } else if (width * height > 1000 * 1000) {
    quality = 60;
  } else {
    quality = 80;
  }

  let compressedBuffer = await image.webp({ quality }).toBuffer();
  let compressedSize = Buffer.byteLength(compressedBuffer);

  while (compressedSize > targetSizeBytes && quality > 10) {
    quality -= 10;
    compressedBuffer = await image.webp({ quality }).toBuffer();
    compressedSize = Buffer.byteLength(compressedBuffer);
  }

  return compressedBuffer;
};
```

This algorithm is fairly straightforward at the moment, focusing on adjusting compression based on image dimensions and size. However, I’ll continue researching ways to enhance it, ensuring it’s more adaptive and robust for various image types and requirements. Checkout an [Example here](https://amstyles.github.io/web-image-optimisation-sample/webp-images.html) & [Performance figures here](https://amstyles.github.io/web-image-optimisation-sample/compressed_results.html).

## WebP Conversion Workflow

Using Azure Blob Triggers, I set up a workflow to listen for new image uploads to Azure Blob Storage. Upon upload, the system checks if an image is already cached. If not, add caching headers to the image. If the image is not already in WebP Format, it downloads the image, applies WebP conversion and compression and then re-uploads it back to storage:

```javascript
if (!blobName.includes("webp")) { //prevents an infinite loop
  const downloadBlockBlobResponse = await originalBlobClient.download();
  const chunks = [];
  for await (const chunk of downloadBlockBlobResponse.readableStreamBody) {
    chunks.push(chunk);
  }
  const originalImageBuffer = Buffer.concat(chunks);
  const webpBuffer = await convertImageBufferToWebp(originalImageBuffer);
  const webpBlobClient = containerClient.getBlockBlobClient(webpBlobName);

  await webpBlobClient.upload(webpBuffer, webpBuffer.length, {
    blobHTTPHeaders: { blobContentType: "image/webp" },
  });
}
```

## Conclusion

By automating image compression and WebP conversion using Azure Blob Triggers, I significantly improved loading times across devices and networks🚀. For context, there are about 12 images displayed on the screen, which were the largest content elements on my page, making them critical for performance. The combination of dynamic compression and WebP conversion strikes a balance between reducing file sizes and maintaining high-quality visuals, ultimately optimizing performance for a smoother user experience.