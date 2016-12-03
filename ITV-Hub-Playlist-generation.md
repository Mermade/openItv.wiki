* Your `productionId` should be in the format `1_9855_0061.001`
* The playlist URL will be `http://old-origin-api.itv.com/playlist/itvonline/{platformId}/{productionId}`
* The `platformId` should be one of:
1. Android
2. Samsung
* You will need to supply a custom HTTP header `hmac` containing a computed token:

## Steps to calculate the `hmac` header token

1. Create a string
2. Set the string to the appropriate `salt` value for your platformId
2.1. Android: `eKoShKddidoeAn`
2.2. Samsung: `aeaKuegnnadnau`
3. Append the productionId in the format `1/9855/0061#001`
4. Take the SHA1 value of the string
5. Convert to hexadecimal
6. Uppercase the result
