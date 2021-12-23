# Summary

SpeedyCdn supports serving and caching images from s3.  The same image operations and pipelining that disk images have are supported.

# Configuration

The following three parameters are needed:

* --originS3ServiceUrl
* --originS3AccessKey
* --originS3SecretKey

Example service urls are "https://s3-us-west-2.amazonaws.com" for AWS us-west-2 and https://nyc3.digitaloceanspaces.com for DigitalOcean nyc3.