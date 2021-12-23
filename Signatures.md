# Summary

Query Parameter and file paths can be restricted with a signature. The signature is constructed from the SHA-256 hash function and used as a Hash-based Message Authentication Code (HMAC). This results in tamper free query strings.

# Turning On

When an Edge server is passed the command-line option "--edgeOriginSignatureKey", then the Edge server will validate all requests with signatures.

# Creating

Signatures are created on an Origin server.  The `/v1/signature/create/{*signaturePath}` endpoint is used.  A signature restricts both the `signaturePath` and the `Query String`.

Here is an example that creates a signature:

```bash
$ curl -H 'ApiKey: ORIGIN_API_KEY' 'http://IP:8000/v1/signature/create/tux.png?resize.WH=300x'
{"Signature":"ce67ada60a0f739b3c9538ce70206118959fc28e331f7f0ba062dc436cdecf90"}
```

Here is how that signature is used:

```bash
$ curl -v 'http://IP:80/v1/images/tux.png?resize.WH=300x&signature=ce67ada60a0f739b3c9538ce70206118959fc28e331f7f0ba062dc436cdecf90'
> GET /v1/images/tux.png?resize.WH=300x&signature=ce67ada60a0f739b3c9538ce70206118959fc28e331f7f0ba062dc436cdecf90 HTTP/1.1
> Host: 192.168.1.184
> User-Agent: curl/7.64.1
> Accept: */*
> 
< HTTP/1.1 200 OK
< Content-Length: 63973
< Content-Type: image/png
< Date: Sat, 11 Dec 2021 21:31:10 GMT
< Server: Kestrel
```

Here is the same signature with a slightly different Url.  Note how the change from `300x` to `300x300` gave a 404.

```bash
$ curl -v 'http://192.168.1.184:80/v1/images/tux.png?resize.WH=300x300&signature=ce67ada60a0f739b3c9538ce70206118959fc28e331f7f0ba062dc436cdecf90'
> GET /v1/images/tux.png?resize.WH=300x300&signature=ce67ada60a0f739b3c9538ce70206118959fc28e331f7f0ba062dc436cdecf90 HTTP/1.1
> Host: 192.168.1.184
> User-Agent: curl/7.64.1
> Accept: */*
> 
< HTTP/1.1 404 Not Found
< Content-Length: 0
< Date: Sat, 11 Dec 2021 21:31:19 GMT
< Server: Kestrel
```