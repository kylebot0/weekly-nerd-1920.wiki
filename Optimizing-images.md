## Images in the web

Every webpage knows it, images in your website. It can sometimes be really annoying to work with, due to images having enormous size which can lead to pages loading slow. With these fixes you can make your website faster and the images load correctly.

## Image size
### Uncompressed image
The uncompressed image size can be conveniently determined by multiplying the image width px value with the image height px value and multiplying the result by `3 bytes` equal to `24 bits` (RGB color system). The result is divided by `1,048,576 (1024 \ * 1024)` to convert the value from bytes to megabytes.

```
(I.E. (100 x 100 x 100) / 1048576 = 0.95 mb)
imageSize = (image_width * image_height * 3) / 1048576
```

If an image size is over 1 megabyte (mb) it can already load in slow. Sometimes you do want higher resolution pictures, but that's mostly with sites that show photos made with a higher end camera model. 

### Compressed image
You can easily compress these images with websites like https://tinypng.com/ . But this only works with static images, images that don't change at all. Dynamic images are harder to compress due to not knowing what source they come from and them often not being downloadable. 
![](https://github.com/kylebot0/weekly-nerd-1920/blob/master/compress.png)


## Webpack
For serving more dynamic or a more automated solution for compressing images you can also use webpack. Specifically the imagemin plugin. You can find more in-depth information on this from https://github.com/itgalaxy/imagemin-webpack . 

#### Simply install it using
```npm install imagemin-webpack --save-dev```

#### And make a webpack.config.js file with the following config
```js
const ImageminPlugin = require("imagemin-webpack");

module.exports = {
  module: {
    rules: [
      {
        test: /\.(jpe?g|png|gif|svg)$/i,
        use: [
          {
            loader: "file-loader" // Or `url-loader` or your other loader
          }
        ]
      }
    ]
  },
  plugins: [
    // Make sure that the plugin is after any plugins that add images, example `CopyWebpackPlugin`
    new ImageminPlugin({
      bail: false, // Ignore errors on corrupted images
      cache: true,
      imageminOptions: {
        // Before using imagemin plugins make sure you have added them in `package.json` (`devDependencies`) and installed them

        // Lossless optimization with custom option
        // Feel free to experiment with options for better result for you
        plugins: [
          ["gifsicle", { interlaced: true }],
          ["jpegtran", { progressive: true }],
          ["optipng", { optimizationLevel: 5 }],
          [
            "svgo",
            {
              plugins: [
                {
                  removeViewBox: false
                }
              ]
            }
          ]
        ]
      }
    })
  ]
};
```

## Image performance
To increase the performance of your site, and for mobile phones. You can also add lazy loading on a image. HTML5 introduced this pretty recently, but it's a nice feature to add to your site. This can only be usefull if the images are not crucial for rendering your page. 

But to add it, simply add loading="lazy" to your image.
```html
<img src="image.jpg" loading="lazy" alt="image" />
```

![](https://github.com/kylebot0/weekly-nerd-1920/blob/master/lazy-loading.gif)

## Progressive images
Although lazy loading does a great job-wise, looking at the problem from a UX perspective, we can see that the user is waiting for the picture to load and looking at the blank space. Downloading photos will take ages on sluggish connections. This is where the radical pictures come to play.

Basically, having a progressive image means that a low-quality image will be shown to the user until a high-quality image has been loaded. A low-resolution image has a significantly smaller file size due to its poor quality and high compression rate, so this image will be loaded very quickly. Between low-resolution and high-quality images, we can have as many images of varying quality as we like, and we can load a higher-quality image on each download.

![](https://github.com/kylebot0/weekly-nerd-1920/blob/master/progressive.jpeg)

#### Another great example is medium.com"
Medium uses a blurred out picture when opening the site, then you get the higher resolution picture. This is also a great alternative.
![](https://github.com/kylebot0/weekly-nerd-1920/blob/master/medium.gif)

## WebP format
WebP image format is developed by Google and is an image format specifically optimized for the web. While using caniuse.com, atleast 80% of all browsers support this format. Although this is not fit for all browser, it can massively decrease the size. Besides that you can also use a fallback to a standar image, by setting the image as the last attribute. 
```html
<picture>
  <source type="image/webp" srcset="image.webp" />
  <source srcset="image.jpg" />
  <img src="image.jpg" alt="Sample image" />
</picture>
```
Although there are numerous online file format converters that can convert images to WebP format, CDN services can easily perform format conversion server-side.


## Conclusion
The web is littered with images with incorrect ratios, pages that take way too long to load. And you can easily fix this with these simple hacks. In my opinion you should always try to compress your images, because there are so many users out there that don't have great internet. Besides only compressing your images, think about other ways to load in images, like medium.com with blurring images, or lazy loading images. Together we can make the web a place that loads in faster!


## Sources
- https://developers.google.com/speed/webp
- https://www.geeksforgeeks.org/what-is-lazy-loading/
- www.medium.com
- https://trinity.one/insights/seo/progressive-images/
- https://github.com/itgalaxy/imagemin-webpack
- https://webpack.js.org/
- https://www.foregroundweb.com/image-size/
- https://tinypng.com/ 