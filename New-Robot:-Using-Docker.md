## How to build Docker images

If you need to build a Docker image locally, you may do it as follows. Replace
`img_name` with the name of the image you would like to build (`base`,
`calibration`, `client`,...).

```
IMG=img_name; docker build -t "kumarrobotics/autonomy:$IMG" -f "$IMG/Dockerfile" .
```
