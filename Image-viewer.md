There is two kind of image viewers

## Thumbnail viewer

The thumbnail image is a regular Vue component : [Gallery](https://github.com/c2corg/c2c_ui/blob/master/src/components/gallery/Gallery.vue). You must declare it and instantiate it in your component.

It's used to show list of associated images, or any list of images (for instance, dashboard). When user clicks on a thumbnail, it calls the fullscreen viewer : 

## Fullscreen viewer

The fullscreen image viewer is a singleton instance of [ImageViewer](https://github.com/c2corg/c2c_ui/blob/master/src/components/image-viewer/ImageViewer.vue) component. It's declared on [App.vue](https://github.com/c2corg/c2c_ui/blob/master/src/App.vue) and accessible everywhere with `$imageViewer`. the typical usage is to call `imageViewer.show(image)` where `image` is an image C2C document.

Important point, the fullscreen viewer will collect all visible image on a page, and will allow user to navigate threw all of them.