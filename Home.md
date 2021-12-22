SpeedyCdn is an on-premise CDN that supports Origin and Edge servers.  The Origin servers store files used by the Edge servers.  Both Origin and Edge can be ran on the same server or different servers.  In theory, multiple Edge servers can run and contact the same Origin server (making them act as CDN POPs).

Edge servers support:

* Pulling Origin images on disk
    * Multiple image operations are supported (such as resize and text watermark)
* Pulling Origin static files on disk
* Pulling S3 images via the Origin
    * Multiple image operations are supported (such as resize and text watermark)
* Creating QR codes
    * Custom text
    * Custom width and height
* Pulling display urls from the Origin
* Pulling uuid urls from the Origin
* Somewhat configurable cache
* Restricting urls and query Parameters with HMAC256 signatures

Origin servers support:

* Storing and delivering images on disk
* Storing and delivering static files
* Retrieving and delivery images via s3
* Management and delivery of display urls
* Management and delivery of uuid urls
* Creation of HMAC256 signatures
