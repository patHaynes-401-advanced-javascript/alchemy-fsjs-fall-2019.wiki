# JSON Web Tokens


* "JSON Web Token (JWT) is an open standard (RFC 7519) that defines a compact and self-contained way for securely transmitting information between parties as a JSON object. This information can be verified and trusted because it is digitally signed. JWTs can be signed using a secret (with the HMAC algorithm) or a public/private key pair using RSA or ECDSA."

* JSON web tokens are a way to bring security to users, my taking their name/password and turning it into an object that has digital signatures attached to it in order to prove its authenticity. JSON web tokens are useful when it comes to authorization and exchanging information. The web token object is broken into three parts.

* Header
{
  "alg": "HS256",
  "typ": "JWT"
}
* Payload
{
  "sub": "1234567890",
  "name": "John Doe",
  "admin": true
}
* Signature
HMACSHA256(
  base64UrlEncode(header) + "." +
  base64UrlEncode(payload),
  secret)


* Typically looks like the following    xxxxx.yyyyy.zzzzz

