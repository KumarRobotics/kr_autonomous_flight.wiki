Docker provides an easy way to running the repo code.  We build our images using the [NVidia Container Toolkit](https://docs.nvidia.com/datacenter/cloud-native/container-toolkit/install-guide.html#docker). 

Please refer to that page to configure your Docker host. You can verify the proper behavior of NVidia Docker with
```
sudo docker run --rm --gpus all nvidia/cuda:11.0-base nvidia-smi
```

### Getting kr_autonomous_flight Images
We build and push automatically our docker images to the [KumarRobotics DockerHub](https://hub.docker.com/repository/registry-1.docker.io/kumarrobotics/autonomy). 

To get the images, you just need to do:
```
# For simulation
docker pull kumarrobotics/autonomy:state_machine
# For the real-world experiment running on the robot
docker pull kumarrobotics/autonomy:FIXME
# For the real-world experiment client
docker pull kumarrobotics/autonomy:client
```
### How to build Docker images

If you need to build a Docker image locally, you may do it as follows. Replace
`img_name` with the name of the image you would like to build (`base`,
`calibration`, `client`,...).

```
IMG=base; docker build -t "kumarrobotics/autonomy:$IMG" -f "autonomy_core/$IMG/Dockerfile" .
```
