> This wiki-page explains how to upload recorded "blobs" to youtube.com.
> 
> ### This wiki page is part of following demo:
>
> https://github.com/muaz-khan/RecordRTC/blob/master/index.html

### Login to Google console

Please go to this page, and search for `youtube`:

* https://console.developers.google.com/apis/library?q=youtube&project=

### Buy/enable/create youtube-data-API

* https://console.developers.google.com/apis/api/youtube.googleapis.com/overview?duration=PT1H&project=

### Set/enable oAuth for your domain

* https://console.developers.google.com/apis/credentials/consent?project=

### Use your own YouTube oAuth clientid

Now search for `data-clientid` on the [`index.html`](https://github.com/muaz-khan/RecordRTC/blob/master/index.html) demo file. You will see this youtube clientid: `41556190767-7amutgh7ug0dfkkeb9fkrpt8j86rv5o3.apps.googleusercontent.com`

Replace text `-------[Your_Unique_OAuth_ID_for_YouTube_API_usage]-------` with real youtube clientid (in the below snippet).

```html
<span 
      class="g-signin" 
      data-callback="signinCallback" 
      data-clientid="-------[Your_Unique_OAuth_ID_for_YouTube_API_usage]-------" 
      data-cookiepolicy="single_host_origin" 
      data-scope="https://www.googleapis.com/auth/youtube.upload https://www.googleapis.com/auth/youtube">
</span>
```