API: [https://github.com/muaz-khan/RecordRTC#getblob](https://github.com/muaz-khan/RecordRTC#getblob)

```javascript
blob = recordRTC.getBlob();
data = new FormData();
data.append('blob', blob);
$.post(data, successCallback); // upload using jQuery or XMLHTTPRequest
```

**Demo using jQuery upload:** [https://github.com/muaz-khan/RecordRTC/blob/master/simple-demos/php-upload-jquery.html](https://github.com/muaz-khan/RecordRTC/blob/master/simple-demos/php-upload-jquery.html)

**Demo using simple javascript upload:** [https://github.com/muaz-khan/RecordRTC/blob/master/simple-demos/php-upload-simple-javascript.html](https://github.com/muaz-khan/RecordRTC/blob/master/simple-demos/php-upload-simple-javascript.html)

**A complete tutorial:** [RecordRTC and Upload to PHP Server](https://muaz-khan.blogspot.com/2017/08/recordrtc-and-upload-to-php-server.html)

[`index.html` (main demo)](https://github.com/muaz-khan/RecordRTC/blob/master/index.html) also has upload-to-php and upload-to-youtube buttons.

**You can find PHP server-side file here:** [https://github.com/muaz-khan/RecordRTC/blob/master/RecordRTC-to-PHP/save.php](https://github.com/muaz-khan/RecordRTC/blob/master/RecordRTC-to-PHP/save.php)

**ASP.NET upload:** <a href="https://github.com/muaz-khan/RecordRTC/tree/master/RecordRTC-to-ASPNETMVC">https://github.com/muaz-khan/RecordRTC/tree/master/RecordRTC-to-ASPNETMVC</a>

**Nodejs upload:** <a href="https://github.com/muaz-khan/RecordRTC/tree/master/RecordRTC-to-Nodejs">https://github.com/muaz-khan/RecordRTC/tree/master/RecordRTC-to-Nodejs</a>

**Java upload:** `someone created a demo. need to find and refer here`

# Upload to YouTube

* https://github.com/muaz-khan/RecordRTC/wiki/Upload-to-YouTube

# TODO

Please contribute to add all non-PHP uploading demos/tutorials here. E.g. upload to Java, upload to ASP.NET etc.