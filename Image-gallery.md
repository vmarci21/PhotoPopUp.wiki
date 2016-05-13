### JavaScript 
* Use the newgallery function, with this parameter:
  * HTML image tags className
```javascript
imagepopup.newgallery('imagagesClassName');
```

### HTML options
* Add Class to img tag:
```html
<img src="http://test.hu/image.jpg" class="imagagesClassName">
```

* Add data-bigsrc to img tag, in order that another image is displayed in the PhotoPopUp window:
```html
<img src="http://test.hu/image.jpg" data-bigsrc="http://test.hu/image_big.jpg" class="imagagesClassName">
```

* Add alt to img tag, in order to caption:
```html
<img src="http://test.hu/image.jpg" alt="caption, this is an image" class="imagagesClassName">
```