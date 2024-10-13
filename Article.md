# Optimizing Image Performance with Dynamic Compression and WebP Conversion

When I first encountered large PNG and JPEG images on my website, the slow loading times became a major issue. This was particularly problematic for users on slower networks. I started by caching the images, which helped on subsequent loads, but the initial load was still slow due to large image sizes.

## Step 1: Caching

I cached the images to speed up subsequent loads. By implementing caching, the website loaded faster after the first visit since the images were already stored locally in the browser. Here's a snippet of how I checked for cached images and set appropriate headers:

```javascript
if (!properties.cacheControl) {
  await originalBlobClient.setHTTPHeaders({
    blobCacheControl: cacheControlValue, //cacheControlValue="public,max-age:604800" [1week]
    blobContentType: properties.contentType,
  });
}
```

## Step 2: Lossy Compression

Next, I began compressing images lossily. For smaller elements like cards, I created a lower resolution version, reserving the high-resolution version for larger displays. This reduced file sizes significantly and optimized the experience for different device sizes.

## Step 3: WebP Format with 80% Compression

For all images, I applied an 80% lossy compression to optimize both file size and quality. This compression was ideal for high-quality images, significantly reducing their size while maintaining visual clarity. Once converted, I uploaded the WebP version back to Azure Blob Storage:

```javascript
const webpBuffer = await sharp(originalImageBuffer)
  .webp({ quality: 80 })
  .toBuffer();

await webpBlobClient.upload(webpBuffer, webpBuffer.length, {
  blobHTTPHeaders: { blobContentType: "image/webp" },
});
```

This approach cut down the size while still offering a visually sharp image.

## Step 4: Dynamic Compression

The issue with uniform compression was that low-resolution images suffered too much quality loss. To solve this, I built a dynamic compression algorithm using the Sharp Node.js library. It adjusts compression based on the image resolution:

- Small images were lightly compressed.
- High-resolution images were compressed aggressively.

```javascript
const convertImageBufferToWebp = async (originalImageBuffer) => {
  const image = sharp(originalImageBuffer);
  const { width, height, size: originalSize } = await image.metadata();

  let quality;
  if (originalSize <= targetSizeBytes) {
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

## WebP Conversion Workflow

Finally, I created a blob trigger that listened for new images uploaded to Azure Blob Storage. When an image was uploaded, I checked if it was already cached. If not, I downloaded the image, converted it to WebP, and uploaded it back to storage:

```javascript
if (!blobName.includes("webp")) {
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

By implementing these strategies, I drastically reduced image loading times. WebP conversion and dynamic compression ensured a fast, high-quality experience across devices.
