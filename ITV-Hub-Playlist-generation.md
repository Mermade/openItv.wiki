Accessing http://old-origin-api.itv.com/playlist/itvonline/samsung/1_9855_0061.001 for example produces the error: `{"Message":"Missing Token"}`.

* Your `productionId` should be in the format `1_9855_0061.001`
* The playlist URL will be `http://old-origin-api.itv.com/playlist/itvonline/{platformId}/{productionId}`
* The `platformId` should be one of:
  * Android
  * Samsung
* You will need to supply a custom HTTP header `hmac` containing a computed token:

## Steps to calculate the `hmac` header token

1. Create a string
2. Set the string to the appropriate [salt](https://en.wikipedia.org/wiki/Salt_(cryptography)) value for your platformId
  1. Android: `eKoShKddidoeAn`
  2. Samsung: `aeaKuegnnadnau`
3. Append the `productionId` in the format `1/9855/0061#001`
4. Take the [SHA1](https://en.wikipedia.org/wiki/SHA-1) value of the string
5. Convert to hexadecimal
6. Uppercase the result

The `hmac` token for the above `productionId` on the `Android` platform should be `24B981ADD6D79F94044F362D26F9952BAB11DE63`

An example of calculating the `hmac` token and sending the playlist request in Node.js is in [playlist.js](https://github.com/Mermade/openItv/blob/master/playlist.js). Examples in other languages should be submitted as Pull-Requests or added to the Wiki.

The `mm3u8` download URL can be obtained by appending the `Playlist.Video.Base` and `MediaFiles[index].Href` values:

````javascript
  "Playlist": {
    "Video": {
      "Duration": "00:10:58:480",
      "Base": "https://itvandroidhls-vh.akamaihd.net/i/",
      "MediaFiles": [
        {
          "Href": "priority/Catchup/1/9855/0061/001/1-9855-0061-001_Almost-Naked-Animals--Series-2-_TX271116_BL,300,400,600,800,1200,_16X9.mp4.csmil/master.m3u8?hdnea=st=1480683528~exp=1480769928~acl=/*~hmac=7ff2e11274dffd99e9262d764d92e9dca53c3cb50e17e7a7f651248c7a174a52",
          "KeyServiceUrl": null
        }
      ],
````

The download URL will only be valid for a short period of time, 24 hours in the example above.

The programme can be downloaded using an `ffmpeg` command-line such as:

`ffmpeg -protocol_whitelist crypto -i {url] {outfile}`

And post-processed into an `mp4` file using

`ffmpeg -i {inputfile.ts} -vcodec copy -acodec copy {outfile.mp4}`